# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-19 16:31 | 45 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 8 | M 5.7 — 252 km SE of Masohi, Indonesia |
| M 4.0-4.9 (light) | 17 | M 4.9 — 294 km E of Levuka, Fiji |
| M 2.5-3.9 (minor) | 20 | M 3.9 — 7 km SSE of Parkfield, CA |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-18 16:00 | 2 | ██ |
| 12-18 17:00 | 1 | █ |
| 12-18 18:00 | 2 | ██ |
| 12-18 19:00 | 5 | █████ |
| 12-18 20:00 | 3 | ███ |
| 12-18 22:00 | 4 | ████ |
| 12-18 23:00 | 3 | ███ |
| 12-19 03:00 | 2 | ██ |
| 12-19 04:00 | 3 | ███ |
| 12-19 05:00 | 1 | █ |
| 12-19 06:00 | 2 | ██ |
| 12-19 08:00 | 2 | ██ |
| 12-19 09:00 | 3 | ███ |
| 12-19 10:00 | 4 | ████ |
| 12-19 11:00 | 1 | █ |
| 12-19 12:00 | 2 | ██ |
| 12-19 13:00 | 1 | █ |
| 12-19 14:00 | 2 | ██ |
| 12-19 15:00 | 1 | █ |
| 12-19 16:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.7 |
| where | 252 km SE of Masohi, Indonesia |
| when (UTC) | 2026-12-19 06:03:01 |
| depth | 10 km |
| coordinates | -5.06, 130.42 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u78j)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.6 |
| where | 6 km ENE of Simi Valley, CA |
| felt by | 1268 people |
| when (UTC) | 2026-12-19 10:34:09 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41592192)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
