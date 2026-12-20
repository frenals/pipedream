# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-20 16:50 | 49 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.8 — South Sandwich Islands region |
| M 4.0-4.9 (light) | 21 | M 4.9 — 146 km WSW of Ternate, Indonesia |
| M 2.5-3.9 (minor) | 24 | M 3.9 — 289 km W of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-19 17:00 | 2 | ██ |
| 12-19 18:00 | 2 | ██ |
| 12-19 19:00 | 1 | █ |
| 12-19 20:00 | 4 | ████ |
| 12-19 21:00 | 4 | ████ |
| 12-19 22:00 | 3 | ███ |
| 12-19 23:00 | 1 | █ |
| 12-20 00:00 | 2 | ██ |
| 12-20 01:00 | 1 | █ |
| 12-20 03:00 | 3 | ███ |
| 12-20 04:00 | 5 | █████ |
| 12-20 05:00 | 1 | █ |
| 12-20 06:00 | 1 | █ |
| 12-20 07:00 | 1 | █ |
| 12-20 08:00 | 3 | ███ |
| 12-20 09:00 | 4 | ████ |
| 12-20 10:00 | 4 | ████ |
| 12-20 12:00 | 1 | █ |
| 12-20 13:00 | 2 | ██ |
| 12-20 14:00 | 1 | █ |
| 12-20 15:00 | 3 | ███ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.8 |
| where | South Sandwich Islands region |
| when (UTC) | 2026-12-20 01:00:18 |
| depth | 10 km |
| coordinates | -60.93, -23.23 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ci)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.6 |
| where | 8 km WSW of Manhattan Beach, CA |
| felt by | 68 people |
| when (UTC) | 2026-12-19 17:31:46 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41592392)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
