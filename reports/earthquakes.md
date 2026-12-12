# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-12 05:07 | 41 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.1 — 238 km W of Adak, Alaska |
| M 4.0-4.9 (light) | 15 | M 4.9 — 120 km SSE of Sarangani, Philippines |
| M 2.5-3.9 (minor) | 22 | M 3.5 — 23 km SSW of Larsen Bay, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-11 05:00 | 4 | ████ |
| 12-11 06:00 | 2 | ██ |
| 12-11 07:00 | 5 | █████ |
| 12-11 09:00 | 1 | █ |
| 12-11 10:00 | 1 | █ |
| 12-11 11:00 | 1 | █ |
| 12-11 12:00 | 3 | ███ |
| 12-11 13:00 | 1 | █ |
| 12-11 14:00 | 1 | █ |
| 12-11 15:00 | 3 | ███ |
| 12-11 16:00 | 3 | ███ |
| 12-11 19:00 | 4 | ████ |
| 12-11 20:00 | 2 | ██ |
| 12-11 21:00 | 1 | █ |
| 12-11 22:00 | 1 | █ |
| 12-12 00:00 | 2 | ██ |
| 12-12 01:00 | 2 | ██ |
| 12-12 02:00 | 3 | ███ |
| 12-12 03:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.1 |
| where | 238 km W of Adak, Alaska |
| when (UTC) | 2026-12-11 13:20:00 |
| depth | 10 km |
| coordinates | 51.63, 179.94 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5lg)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 5.0 |
| where | 77 km ENE of Mutsu, Japan |
| felt by | 1 people |
| when (UTC) | 2026-12-11 12:58:22 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ld)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
