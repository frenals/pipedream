# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-29 19:37 | 32 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.3 — 48 km E of ‘Ohonua, Tonga |
| M 4.0-4.9 (light) | 8 | M 4.7 — Southwest Indian Ridge |
| M 2.5-3.9 (minor) | 20 | M 3.9 — 37 km ESE of Panguipulli, Chile |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-28 19:00 | 1 | █ |
| 12-28 21:00 | 1 | █ |
| 12-28 23:00 | 2 | ██ |
| 12-29 00:00 | 1 | █ |
| 12-29 01:00 | 2 | ██ |
| 12-29 04:00 | 1 | █ |
| 12-29 05:00 | 1 | █ |
| 12-29 07:00 | 4 | ████ |
| 12-29 08:00 | 2 | ██ |
| 12-29 09:00 | 4 | ████ |
| 12-29 10:00 | 2 | ██ |
| 12-29 11:00 | 1 | █ |
| 12-29 13:00 | 3 | ███ |
| 12-29 14:00 | 2 | ██ |
| 12-29 15:00 | 2 | ██ |
| 12-29 16:00 | 2 | ██ |
| 12-29 17:00 | 1 | █ |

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
| felt by | 244 people |
| when (UTC) | 2026-12-29 09:31:03 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41381831)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
