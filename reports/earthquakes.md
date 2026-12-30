# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-30 04:58 | 40 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 5 | M 5.3 — 48 km E of ‘Ohonua, Tonga |
| M 4.0-4.9 (light) | 9 | M 4.9 — South Sandwich Islands region |
| M 2.5-3.9 (minor) | 26 | M 3.9 — 36 km SE of Panguipulli, Chile |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-29 05:00 | 1 | █ |
| 12-29 07:00 | 4 | ████ |
| 12-29 08:00 | 2 | ██ |
| 12-29 09:00 | 4 | ████ |
| 12-29 10:00 | 2 | ██ |
| 12-29 11:00 | 1 | █ |
| 12-29 13:00 | 4 | ████ |
| 12-29 14:00 | 2 | ██ |
| 12-29 15:00 | 2 | ██ |
| 12-29 16:00 | 2 | ██ |
| 12-29 17:00 | 1 | █ |
| 12-29 19:00 | 1 | █ |
| 12-29 22:00 | 1 | █ |
| 12-29 23:00 | 3 | ███ |
| 12-30 01:00 | 2 | ██ |
| 12-30 02:00 | 3 | ███ |
| 12-30 03:00 | 4 | ████ |
| 12-30 04:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.3 |
| where | 48 km E of ‘Ohonua, Tonga |
| when (UTC) | 2026-12-29 13:17:41 |
| depth | 10 km |
| coordinates | -21.38, -174.49 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u97g)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.1 |
| where | 9 km WSW of Hermosa Beach, CA |
| felt by | 259 people |
| when (UTC) | 2026-12-29 09:31:03 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41381831)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
