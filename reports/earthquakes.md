# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-24 18:18 | 43 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 10 | M 5.4 — Pacific-Antarctic Ridge |
| M 4.0-4.9 (light) | 11 | M 4.8 — 15 km NNE of Netrakona, Bangladesh |
| M 2.5-3.9 (minor) | 22 | M 3.9 — 44 km NNW of Juneau, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-23 19:00 | 2 | ██ |
| 12-23 20:00 | 4 | ████ |
| 12-23 21:00 | 1 | █ |
| 12-23 22:00 | 2 | ██ |
| 12-24 00:00 | 3 | ███ |
| 12-24 01:00 | 4 | ████ |
| 12-24 02:00 | 2 | ██ |
| 12-24 03:00 | 3 | ███ |
| 12-24 04:00 | 1 | █ |
| 12-24 05:00 | 2 | ██ |
| 12-24 06:00 | 1 | █ |
| 12-24 07:00 | 5 | █████ |
| 12-24 08:00 | 2 | ██ |
| 12-24 12:00 | 2 | ██ |
| 12-24 14:00 | 3 | ███ |
| 12-24 15:00 | 2 | ██ |
| 12-24 16:00 | 3 | ███ |
| 12-24 17:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | Pacific-Antarctic Ridge |
| when (UTC) | 2026-12-24 05:55:15 |
| depth | 10 km |
| coordinates | -56.64, -141.79 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u89z)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.0 |
| where | 9 km S of Greenfield, Ohio |
| felt by | 112 people |
| when (UTC) | 2026-12-24 01:53:34 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u88x)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
