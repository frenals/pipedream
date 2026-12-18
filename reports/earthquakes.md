# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-18 17:23 | 40 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 1 | M 7.1 — East of Hokkaido, Japan |
| M 5.0-5.9 (moderate) | 3 | M 5.9 — 76 km SSW of Ende, Indonesia |
| M 4.0-4.9 (light) | 10 | M 4.9 — 100 km SSE of Lorengau, Papua New Guinea |
| M 2.5-3.9 (minor) | 26 | M 3.9 — 9 km ESE of Lopez Point, CA |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-17 17:00 | 1 | █ |
| 12-17 18:00 | 1 | █ |
| 12-17 21:00 | 1 | █ |
| 12-17 22:00 | 2 | ██ |
| 12-18 01:00 | 1 | █ |
| 12-18 02:00 | 2 | ██ |
| 12-18 03:00 | 5 | █████ |
| 12-18 04:00 | 1 | █ |
| 12-18 05:00 | 2 | ██ |
| 12-18 06:00 | 3 | ███ |
| 12-18 07:00 | 2 | ██ |
| 12-18 08:00 | 2 | ██ |
| 12-18 10:00 | 5 | █████ |
| 12-18 11:00 | 1 | █ |
| 12-18 12:00 | 3 | ███ |
| 12-18 13:00 | 3 | ███ |
| 12-18 15:00 | 2 | ██ |
| 12-18 16:00 | 3 | ███ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 7.1 |
| where | East of Hokkaido, Japan |
| when (UTC) | 2026-12-18 12:54:45 |
| depth | 79.7 km |
| coordinates | 44.03, 147.61 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u727)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.9 |
| where | 9 km ESE of Lopez Point, CA |
| felt by | 98 people |
| when (UTC) | 2026-12-18 12:49:37 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75480136)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
