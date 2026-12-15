# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-15 09:29 | 33 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.7 — 46 km ENE of Ossora, Russia |
| M 4.0-4.9 (light) | 11 | M 4.8 — 48 km E of Ossora, Russia |
| M 2.5-3.9 (minor) | 19 | M 3.4 — 159 km SE of Atka, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-14 09:00 | 1 | █ |
| 12-14 10:00 | 2 | ██ |
| 12-14 11:00 | 5 | █████ |
| 12-14 14:00 | 2 | ██ |
| 12-14 15:00 | 1 | █ |
| 12-14 16:00 | 1 | █ |
| 12-14 19:00 | 2 | ██ |
| 12-14 20:00 | 1 | █ |
| 12-14 21:00 | 4 | ████ |
| 12-14 22:00 | 2 | ██ |
| 12-14 23:00 | 2 | ██ |
| 12-15 00:00 | 1 | █ |
| 12-15 01:00 | 1 | █ |
| 12-15 02:00 | 3 | ███ |
| 12-15 04:00 | 1 | █ |
| 12-15 06:00 | 1 | █ |
| 12-15 08:00 | 2 | ██ |
| 12-15 09:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.7 |
| where | 46 km ENE of Ossora, Russia |
| when (UTC) | 2026-12-14 10:08:23 |
| depth | 10 km |
| coordinates | 59.41, 163.83 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u63y)

## Most reported as felt

_No felt reports in the window._

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
