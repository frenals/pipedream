# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-07 06:16 | 47 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 5 | M 5.6 — D'Entrecasteaux Islands region |
| M 4.0-4.9 (light) | 17 | M 4.9 — 249 km E of Levuka, Fiji |
| M 2.5-3.9 (minor) | 25 | M 3.6 — 272 km SW of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-06 06:00 | 2 | ██ |
| 12-06 07:00 | 1 | █ |
| 12-06 08:00 | 1 | █ |
| 12-06 09:00 | 2 | ██ |
| 12-06 10:00 | 2 | ██ |
| 12-06 11:00 | 1 | █ |
| 12-06 12:00 | 3 | ███ |
| 12-06 13:00 | 3 | ███ |
| 12-06 16:00 | 3 | ███ |
| 12-06 17:00 | 2 | ██ |
| 12-06 18:00 | 4 | ████ |
| 12-06 19:00 | 6 | ██████ |
| 12-06 22:00 | 1 | █ |
| 12-06 23:00 | 4 | ████ |
| 12-07 00:00 | 3 | ███ |
| 12-07 01:00 | 2 | ██ |
| 12-07 02:00 | 2 | ██ |
| 12-07 03:00 | 2 | ██ |
| 12-07 04:00 | 2 | ██ |
| 12-07 05:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.6 |
| where | D'Entrecasteaux Islands region |
| when (UTC) | 2026-12-06 12:21:33 |
| depth | 10 km |
| coordinates | -9.89, 154.18 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug3j)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.2 |
| where | 8 km WSW of Manhattan Beach, CA |
| felt by | 395 people |
| when (UTC) | 2026-12-07 03:20:51 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41586640)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
