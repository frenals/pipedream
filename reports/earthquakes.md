# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-21 20:48 | 38 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.3 — 32 km ESE of Erciş, Turkey |
| M 4.0-4.9 (light) | 18 | M 4.9 — 28 km W of Liuli, Tanzania |
| M 2.5-3.9 (minor) | 17 | M 3.9 — 131 km SE of Perryville, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-20 21:00 | 1 | █ |
| 12-20 22:00 | 1 | █ |
| 12-21 00:00 | 4 | ████ |
| 12-21 01:00 | 3 | ███ |
| 12-21 04:00 | 2 | ██ |
| 12-21 05:00 | 3 | ███ |
| 12-21 06:00 | 3 | ███ |
| 12-21 07:00 | 3 | ███ |
| 12-21 08:00 | 2 | ██ |
| 12-21 12:00 | 1 | █ |
| 12-21 13:00 | 4 | ████ |
| 12-21 14:00 | 2 | ██ |
| 12-21 16:00 | 3 | ███ |
| 12-21 18:00 | 4 | ████ |
| 12-21 19:00 | 1 | █ |
| 12-21 20:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.3 |
| where | 32 km ESE of Erciş, Turkey |
| when (UTC) | 2026-12-21 12:40:37 |
| depth | 10 km |
| coordinates | 38.87, 43.68 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7lg)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.7 |
| where | 8 km SSE of Houston, Alaska |
| felt by | 404 people |
| when (UTC) | 2026-12-21 07:34:50 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026zekxnz)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
