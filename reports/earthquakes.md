# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-20 03:41 | 45 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 5 | M 5.8 — South Sandwich Islands region |
| M 4.0-4.9 (light) | 18 | M 4.9 — 294 km E of Levuka, Fiji |
| M 2.5-3.9 (minor) | 22 | M 3.9 — 289 km W of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-19 04:00 | 3 | ███ |
| 12-19 05:00 | 1 | █ |
| 12-19 06:00 | 2 | ██ |
| 12-19 08:00 | 2 | ██ |
| 12-19 09:00 | 2 | ██ |
| 12-19 10:00 | 4 | ████ |
| 12-19 11:00 | 1 | █ |
| 12-19 12:00 | 2 | ██ |
| 12-19 13:00 | 1 | █ |
| 12-19 14:00 | 4 | ████ |
| 12-19 15:00 | 2 | ██ |
| 12-19 16:00 | 1 | █ |
| 12-19 17:00 | 2 | ██ |
| 12-19 18:00 | 2 | ██ |
| 12-19 19:00 | 1 | █ |
| 12-19 20:00 | 4 | ████ |
| 12-19 21:00 | 4 | ████ |
| 12-19 22:00 | 3 | ███ |
| 12-19 23:00 | 1 | █ |
| 12-20 00:00 | 2 | ██ |
| 12-20 01:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.8 |
| where | South Sandwich Islands region |
| when (UTC) | 2026-12-20 01:00:18 |
| depth | 10 km |
| coordinates | -60.93, -23.23 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ci)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.6 |
| where | 6 km ENE of Simi Valley, CA |
| felt by | 1384 people |
| when (UTC) | 2026-12-19 10:34:09 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41592192)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
