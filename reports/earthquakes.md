# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-27 17:47 | 38 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 6 | M 5.5 — 190 km SSE of Baubau, Indonesia |
| M 4.0-4.9 (light) | 13 | M 4.9 — 47 km NNE of Chamba, India |
| M 2.5-3.9 (minor) | 19 | M 3.5 — 68 km ESE of Sand Point, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-26 18:00 | 3 | ███ |
| 12-26 21:00 | 4 | ████ |
| 12-26 22:00 | 5 | █████ |
| 12-27 00:00 | 4 | ████ |
| 12-27 01:00 | 1 | █ |
| 12-27 02:00 | 1 | █ |
| 12-27 03:00 | 2 | ██ |
| 12-27 04:00 | 2 | ██ |
| 12-27 05:00 | 2 | ██ |
| 12-27 06:00 | 2 | ██ |
| 12-27 07:00 | 1 | █ |
| 12-27 08:00 | 2 | ██ |
| 12-27 09:00 | 2 | ██ |
| 12-27 10:00 | 1 | █ |
| 12-27 11:00 | 2 | ██ |
| 12-27 12:00 | 1 | █ |
| 12-27 13:00 | 2 | ██ |
| 12-27 15:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.5 |
| where | 190 km SSE of Baubau, Indonesia |
| when (UTC) | 2026-12-26 21:08:37 |
| depth | 639.4 km |
| coordinates | -6.95, 123.47 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pf)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.9 |
| where | 47 km NNE of Chamba, India |
| felt by | 7 people |
| when (UTC) | 2026-12-27 12:29:03 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8tp)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
