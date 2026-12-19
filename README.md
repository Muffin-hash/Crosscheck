# Crosscheck

Replay GTFS-realtime feeds to find where **service alerts**, **trip updates** and **vehicle positions** contradict each other.

Transit agencies publish these feeds separately, often from different systems. When they disagree, riders see an app announce "no service" while the same route shows arrivals, or trips disappear with no explanation. Crosscheck records or loads feed snapshots, replays them in time order, flags the contradictions, and shows how long each one stayed visible.

## Features

- 12 contradiction rules across alerts, trip updates and vehicle positions
- Episode tracking: repeated findings are merged into one episode with a first-seen time, last-seen time and duration
- Single-file HTML report with a severity-over-time chart, a filterable timeline and the feed evidence behind each finding (no network access or external libraries needed to view it)
- Replays archived feeds as well as live recordings
- Optional GTFS static input for schedule-based delay and unknown-ID checks
- Synthetic demo with known, injected contradictions
- New rules are small functions registered with a decorator

## Install

Requires Python 3.9+.

```bash
pip install -r requirements.txt     # or: pip install -e .
```

## Quick start

```bash
python -m crosscheck demo --out demo_out
```

This generates a small GTFS feed and 45 one-minute snapshots with contradictions injected at known times, replays them, and writes `demo_out/report.html` and `demo_out/findings.json`. Open the report in a browser.

## Use it on real feeds

**1. Record snapshots.** This polls your agency's endpoints and saves the raw protobuf:

```bash
python -m crosscheck record \
  --alerts  https://agency.example/gtfs-rt/alerts \
  --trips   https://agency.example/gtfs-rt/tripupdates \
  --vehicles https://agency.example/gtfs-rt/vehiclepositions \
  --out snaps --interval 30 --count 120
```

Pass whichever feeds you have. Add any required API keys to the URLs.

**2. Replay them.**

```bash
python -m crosscheck replay --snapshots snaps --gtfs gtfs.zip --html report.html --json findings.json
```

`--gtfs` is optional and accepts a zip file or a directory.

### Snapshot format

A snapshot directory holds files named `<epoch>_<name>.pb`, for example `1766131200_alerts.pb`. Files that share an epoch prefix are merged into one snapshot, so each feed can be its own file. A single combined feed works too. Files without a numeric prefix use their feed header timestamp instead. This means you can replay feeds you archived yourself in the same layout.

### Options

| Flag | Default | Meaning |
|---|---|---|
| `--delay-ok` | 300 | Median delay (seconds) below which a "significant delays" alert counts as contradicted |
| `--big-delay` | 600 | Median delay (seconds) that should be covered by an alert |
| `--window` | 3600 | How far ahead (seconds) a prediction counts as upcoming service |
| `--min-trips` | 3 | Minimum trips needed for delay statistics |

## Rules

| Rule | Severity | What it flags |
|---|---|---|
| `ALERT_VS_ACTIVE_SERVICE` | high | A NO_SERVICE alert (or a DETOUR alert on a stop) while trip updates still predict service there |
| `CANCELED_BUT_VEHICLE_REPORTING` | high | A trip is canceled but a vehicle still reports on it |
| `DUPLICATE_TRIP_CONFLICT` | high / medium | The same trip appears in several updates with conflicting relationship or delay |
| `ALERT_DELAY_VS_ON_TIME` | medium | A "significant delays" alert while trips run close to schedule |
| `UNANNOUNCED_DELAYS` | medium | Large delays on a route with no active alert |
| `CANCELLATION_WITHOUT_ALERT` | medium / low | Canceled trips with no alert covering the route or trip |
| `TIME_ORDER_VIOLATION` | medium | Predicted stop times go backwards within one trip update |
| `UNKNOWN_REFERENCE` | medium / low | Trip, route or stop IDs that are missing from GTFS static |
| `ALERT_TEXT_VS_EFFECT` | medium | Alert text says suspended or delayed, but the effect is NO_EFFECT or ADDITIONAL_SERVICE |
| `ALERT_VS_ALERT` | medium | A NO_SERVICE alert and an ADDITIONAL_SERVICE or NO_EFFECT alert on the same entity |
| `EXPIRED_ALERT_STILL_PUBLISHED` | low | An alert is still in the feed after its active period ended |
| `DELAY_FIELD_MISMATCH` | low | Trip-level delay disagrees with stop-level delays |

### Adding a rule

```python
from crosscheck.rules import rule, Finding

@rule("MY_RULE", "One-line description shown in the report.")
def my_rule(ctx):
    out = []
    for tu in ctx.canceled:
        ...  # inspect ctx.snap, ctx.alerts, ctx.running, ctx.st (static), ctx.cfg
        out.append(Finding("MY_RULE", 2, f"MY_RULE|{tu.trip_id}", ctx.ts,
                           "Title", "Detail", [f"trip:{tu.trip_id}"], {"any": "evidence"}))
    return out
```

The `key` must be stable across snapshots. Findings with the same key in consecutive snapshots become one episode.

## How it works

```
*.pb snapshots ──► model.py ──► rules.py ──► replay.py ──► report.py
 (protobuf)        decode       detect per    stitch into   HTML + JSON
                                snapshot      episodes
```

| File | Role |
|---|---|
| `model.py` | Decodes protobuf into plain dataclasses |
| `static.py` | Loads GTFS static from a zip or directory |
| `rules.py` | Contradiction detectors and per-snapshot context |
| `replay.py` | Loads snapshots, runs rules, builds episodes |
| `report.py` | Writes the self-contained HTML report |
| `synth.py` | Generates the demo data |
| `cli.py` | `demo`, `record` and `replay` commands |

## Limitations

- Findings are flags for review, not verdicts. An agency can legitimately run partial service under a NO_SERVICE alert.
- Alert text matching uses English keywords only.
- Scheduled times use midnight-based service days and do not handle the noon-minus-12h rule on DST changeover days.
- GTFS static `stop_times.txt` is loaded fully into memory, which is fine for most agencies but heavy for very large networks.
- Detection thresholds are simple defaults. Tune them per agency.

## Tests

```bash
pip install -e ".[test]"
python -m pytest
```

The tests replay the synthetic recording and check that each injected contradiction is found for the minutes it was injected.
