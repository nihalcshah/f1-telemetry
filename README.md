# f1-telemetry

An interactive F1 telemetry visualizer built on the [OpenF1 API](https://openf1.org). Open `index.html` in any browser — no build step, no dependencies.

## What it does

The circuit map is drawn entirely from raw GPS telemetry data. There's no hardcoded track geometry — the layout emerges from the car's own position data (`/location` endpoint), colored by speed, throttle, brake, or gear at each point.

### Features

- **Circuit heat map** — color each segment of the lap by speed (blue → green → yellow → red), throttle %, brake zones, or gear
- **Two-driver comparison** — overlay any two drivers' fastest laps. Driver A is the speed-colored line; Driver B is a glowing cyan line underneath
- **Telemetry traces** — speed, throttle %, brake, gear, and DRS charts for the full lap, synced to the circuit map
- **Sector times** — S1/S2/S3 breakdown with green/gray highlighting to show where each driver is faster
- **Hover inspection** — move the cursor over any point on the circuit to see live speed, gear, throttle, and brake at that moment, with a crosshair on all charts
- **Lap replay** — animated car traces around the circuit at 4× realtime with a fading trail
- **Year + race selector** — full 2022–2026 season coverage, auto-selects the most recent completed race

## Usage

```bash
open index.html
```

Or serve locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Data source

All data is fetched live from the [OpenF1 API](https://openf1.org) — free, no API key required.

| Endpoint | Used for |
|----------|----------|
| `/sessions` | Race list by year |
| `/drivers` | Driver names and teams |
| `/position` | Final race standings (to auto-select P1/P2) |
| `/laps` | Fastest lap identification |
| `/location` | GPS X/Y coordinates (circuit geometry + replay) |
| `/car_data` | Speed, throttle, brake, gear, DRS |

**Best data coverage:** 2023 and 2024 seasons. Some 2025/2026 sessions may not yet have `location` data available; the app falls back to full-session data and slices by lap timestamp.

## Notes

- GPS coordinates from `/location` are in meters relative to a circuit reference point, not lat/lon. The canvas transform normalizes them to fit the viewport.
- Car data and location data are sampled at ~3.7 Hz and merged by nearest timestamp.
- Lap times and sector splits come from the `/laps` endpoint directly; sector time comparisons require both drivers to have valid sector data.
