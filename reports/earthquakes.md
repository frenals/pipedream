# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-24 04:54 | 50 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 6 | M 5.3 — South Sandwich Islands region |
| M 4.0-4.9 (light) | 15 | M 4.9 — 71 km SSE of Copiapó, Chile |
| M 2.5-3.9 (minor) | 29 | M 3.6 — 60 km S of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-23 05:00 | 3 | ███ |
| 12-23 06:00 | 1 | █ |
| 12-23 07:00 | 1 | █ |
| 12-23 08:00 | 2 | ██ |
| 12-23 09:00 | 3 | ███ |
| 12-23 10:00 | 1 | █ |
| 12-23 11:00 | 1 | █ |
| 12-23 12:00 | 4 | ████ |
| 12-23 13:00 | 6 | ██████ |
| 12-23 14:00 | 1 | █ |
| 12-23 15:00 | 1 | █ |
| 12-23 16:00 | 1 | █ |
| 12-23 17:00 | 4 | ████ |
| 12-23 19:00 | 2 | ██ |
| 12-23 20:00 | 4 | ████ |
| 12-23 21:00 | 1 | █ |
| 12-23 22:00 | 2 | ██ |
| 12-24 00:00 | 3 | ███ |
| 12-24 01:00 | 4 | ████ |
| 12-24 02:00 | 2 | ██ |
| 12-24 03:00 | 2 | ██ |
| 12-24 04:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.3 |
| where | South Sandwich Islands region |
| when (UTC) | 2026-12-23 16:21:55 |
| depth | 35 km |
| coordinates | -57.78, -25.22 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u83r)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.3 |
| where | 3 km NE of San Ramon, CA |
| felt by | 234 people |
| when (UTC) | 2026-12-23 10:02:57 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75482781)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
