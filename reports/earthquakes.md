# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-17 17:39 | 44 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.7 — Rat Islands, Aleutian Islands, Alaska |
| M 4.0-4.9 (light) | 14 | M 4.9 — 55 km ENE of Ossora, Russia |
| M 2.5-3.9 (minor) | 27 | M 3.9 — 48 km NNE of Petersville, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-16 18:00 | 3 | ███ |
| 12-16 19:00 | 2 | ██ |
| 12-16 20:00 | 2 | ██ |
| 12-16 21:00 | 6 | ██████ |
| 12-16 22:00 | 2 | ██ |
| 12-16 23:00 | 1 | █ |
| 12-17 03:00 | 1 | █ |
| 12-17 04:00 | 3 | ███ |
| 12-17 05:00 | 1 | █ |
| 12-17 06:00 | 2 | ██ |
| 12-17 07:00 | 2 | ██ |
| 12-17 08:00 | 2 | ██ |
| 12-17 09:00 | 1 | █ |
| 12-17 10:00 | 4 | ████ |
| 12-17 11:00 | 1 | █ |
| 12-17 12:00 | 2 | ██ |
| 12-17 13:00 | 2 | ██ |
| 12-17 14:00 | 2 | ██ |
| 12-17 15:00 | 2 | ██ |
| 12-17 16:00 | 2 | ██ |
| 12-17 17:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.7 |
| where | Rat Islands, Aleutian Islands, Alaska |
| when (UTC) | 2026-12-16 21:13:02 |
| depth | 146 km |
| coordinates | 52.35, 178.2 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6me)

## Most reported as felt

_No felt reports in the window._

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
