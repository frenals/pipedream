# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-11-28 19:33 | 52 | 7 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 1 | M 6.7 — 62 km NNW of Yelizovo, Russia |
| M 5.0-5.9 (moderate) | 5 | M 5.5 — 189 km N of Hicks Bay, New Zealand |
| M 4.0-4.9 (light) | 14 | M 4.8 — 167 km N of Hicks Bay, New Zealand |
| M 2.5-3.9 (minor) | 32 | M 3.8 — 6 km SW of Manhattan Beach, CA |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 11-27 20:00 | 2 | ██ |
| 11-27 21:00 | 2 | ██ |
| 11-27 22:00 | 2 | ██ |
| 11-27 23:00 | 4 | ████ |
| 11-28 00:00 | 3 | ███ |
| 11-28 01:00 | 3 | ███ |
| 11-28 02:00 | 3 | ███ |
| 11-28 03:00 | 3 | ███ |
| 11-28 05:00 | 2 | ██ |
| 11-28 06:00 | 1 | █ |
| 11-28 07:00 | 1 | █ |
| 11-28 08:00 | 2 | ██ |
| 11-28 09:00 | 1 | █ |
| 11-28 10:00 | 1 | █ |
| 11-28 11:00 | 2 | ██ |
| 11-28 13:00 | 2 | ██ |
| 11-28 15:00 | 2 | ██ |
| 11-28 17:00 | 7 | ███████ |
| 11-28 18:00 | 7 | ███████ |
| 11-28 19:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 6.7 |
| where | 62 km NNW of Yelizovo, Russia |
| when (UTC) | 2026-11-28 13:15:07 |
| depth | 191 km |
| coordinates | 53.7, 157.99 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue3p)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 5.0 |
| where | 5 km SW of Manhattan Beach, CA |
| felt by | 19747 people |
| when (UTC) | 2026-11-28 17:30:29 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
