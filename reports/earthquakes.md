# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-22 18:45 | 29 | 3 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.5 — 54 km W of Atka, Alaska |
| M 4.0-4.9 (light) | 13 | M 4.9 — 41 km WSW of Carahue, Chile |
| M 2.5-3.9 (minor) | 12 | M 3.9 — 83 km NNW of Arthurs Point, New Zealand |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-21 18:00 | 1 | █ |
| 12-21 19:00 | 1 | █ |
| 12-21 20:00 | 3 | ███ |
| 12-21 21:00 | 2 | ██ |
| 12-21 23:00 | 1 | █ |
| 12-22 00:00 | 1 | █ |
| 12-22 01:00 | 1 | █ |
| 12-22 02:00 | 1 | █ |
| 12-22 03:00 | 1 | █ |
| 12-22 04:00 | 1 | █ |
| 12-22 05:00 | 1 | █ |
| 12-22 06:00 | 1 | █ |
| 12-22 07:00 | 1 | █ |
| 12-22 09:00 | 3 | ███ |
| 12-22 10:00 | 1 | █ |
| 12-22 11:00 | 1 | █ |
| 12-22 12:00 | 2 | ██ |
| 12-22 14:00 | 1 | █ |
| 12-22 15:00 | 2 | ██ |
| 12-22 16:00 | 2 | ██ |
| 12-22 17:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.5 |
| where | 54 km W of Atka, Alaska |
| when (UTC) | 2026-12-21 20:47:04 |
| depth | 118.5 km |
| coordinates | 52.22, -175.0 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7qu)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.0 |
| where | 3 km SE of Ontario, CA |
| felt by | 383 people |
| when (UTC) | 2026-12-22 09:36:23 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41593248)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
