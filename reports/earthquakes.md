# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2027-01-01 05:24 | 48 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 1 | M 5.1 — 248 km ESE of Biak, Indonesia |
| M 4.0-4.9 (light) | 6 | M 4.8 — 92 km SSE of Lakatoro, Vanuatu |
| M 2.5-3.9 (minor) | 41 | M 3.9 — 87 km WNW of Coquimbo, Chile |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 01-01 01:00 | 2 | ██ |
| 01-01 02:00 | 1 | █ |
| 01-01 03:00 | 1 | █ |
| 01-01 04:00 | 1 | █ |
| 12-31 05:00 | 3 | ███ |
| 12-31 06:00 | 3 | ███ |
| 12-31 07:00 | 1 | █ |
| 12-31 08:00 | 6 | ██████ |
| 12-31 09:00 | 2 | ██ |
| 12-31 10:00 | 1 | █ |
| 12-31 11:00 | 4 | ████ |
| 12-31 12:00 | 1 | █ |
| 12-31 13:00 | 2 | ██ |
| 12-31 14:00 | 2 | ██ |
| 12-31 15:00 | 1 | █ |
| 12-31 16:00 | 3 | ███ |
| 12-31 17:00 | 3 | ███ |
| 12-31 18:00 | 5 | █████ |
| 12-31 19:00 | 1 | █ |
| 12-31 20:00 | 2 | ██ |
| 12-31 22:00 | 2 | ██ |
| 12-31 23:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.1 |
| where | 248 km ESE of Biak, Indonesia |
| when (UTC) | 2026-12-31 11:37:04 |
| depth | 25.6 km |
| coordinates | -2.17, 138.08 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9kz)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.0 |
| where | 11 km WSW of Manhattan Beach, CA |
| felt by | 114 people |
| when (UTC) | 2026-12-31 18:26:20 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41382551)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
