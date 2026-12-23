# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-23 04:49 | 27 | 3 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.4 — 120 km S of Akureyri, Iceland |
| M 4.0-4.9 (light) | 11 | M 4.9 — 41 km WSW of Carahue, Chile |
| M 2.5-3.9 (minor) | 13 | M 3.9 — 83 km NNW of Arthurs Point, New Zealand |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-22 05:00 | 1 | █ |
| 12-22 06:00 | 1 | █ |
| 12-22 07:00 | 1 | █ |
| 12-22 08:00 | 1 | █ |
| 12-22 09:00 | 3 | ███ |
| 12-22 10:00 | 1 | █ |
| 12-22 11:00 | 1 | █ |
| 12-22 12:00 | 2 | ██ |
| 12-22 14:00 | 1 | █ |
| 12-22 15:00 | 2 | ██ |
| 12-22 16:00 | 2 | ██ |
| 12-22 17:00 | 1 | █ |
| 12-22 19:00 | 2 | ██ |
| 12-22 20:00 | 2 | ██ |
| 12-22 21:00 | 1 | █ |
| 12-22 23:00 | 1 | █ |
| 12-23 01:00 | 2 | ██ |
| 12-23 03:00 | 1 | █ |
| 12-23 04:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 120 km S of Akureyri, Iceland |
| when (UTC) | 2026-12-22 17:43:31 |
| depth | 10 km |
| coordinates | 64.61, -17.79 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7xj)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.7 |
| where | 3 km NE of San Ramon, CA |
| felt by | 874 people |
| when (UTC) | 2026-12-22 23:23:33 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75482216)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
