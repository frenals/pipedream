# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-04 12:58 | 74 | 11 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.4 — 121 km S of Unalaska, Alaska |
| M 4.0-4.9 (light) | 18 | M 4.9 — South Sandwich Islands region |
| M 2.5-3.9 (minor) | 53 | M 3.9 — 114 km ESE of Akutan, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-03 13:00 | 3 | ███ |
| 12-03 14:00 | 6 | ██████ |
| 12-03 15:00 | 8 | ████████ |
| 12-03 16:00 | 4 | ████ |
| 12-03 17:00 | 2 | ██ |
| 12-03 18:00 | 3 | ███ |
| 12-03 19:00 | 8 | ████████ |
| 12-03 20:00 | 11 | ███████████ |
| 12-03 21:00 | 2 | ██ |
| 12-03 22:00 | 3 | ███ |
| 12-03 23:00 | 4 | ████ |
| 12-04 00:00 | 4 | ████ |
| 12-04 01:00 | 4 | ████ |
| 12-04 02:00 | 1 | █ |
| 12-04 03:00 | 2 | ██ |
| 12-04 04:00 | 1 | █ |
| 12-04 05:00 | 2 | ██ |
| 12-04 06:00 | 2 | ██ |
| 12-04 08:00 | 2 | ██ |
| 12-04 09:00 | 1 | █ |
| 12-04 11:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 121 km S of Unalaska, Alaska |
| when (UTC) | 2026-12-04 03:23:21 |
| depth | 17.5 km |
| coordinates | 52.78, -166.63 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufjc)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.0 |
| where | 7 km WSW of Manhattan Beach, CA |
| felt by | 3046 people |
| when (UTC) | 2026-12-03 20:05:50 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41584824)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
