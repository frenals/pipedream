# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-06 05:51 | 49 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 0 | - |
| M 4.0-4.9 (light) | 20 | M 4.9 — 96 km SE of Ozernovskiy, Russia |
| M 2.5-3.9 (minor) | 29 | M 3.9 — 272 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-05 06:00 | 2 | ██ |
| 12-05 07:00 | 2 | ██ |
| 12-05 08:00 | 3 | ███ |
| 12-05 09:00 | 2 | ██ |
| 12-05 10:00 | 1 | █ |
| 12-05 11:00 | 1 | █ |
| 12-05 12:00 | 3 | ███ |
| 12-05 13:00 | 4 | ████ |
| 12-05 14:00 | 2 | ██ |
| 12-05 15:00 | 2 | ██ |
| 12-05 16:00 | 2 | ██ |
| 12-05 18:00 | 3 | ███ |
| 12-05 19:00 | 2 | ██ |
| 12-05 20:00 | 2 | ██ |
| 12-05 21:00 | 6 | ██████ |
| 12-05 22:00 | 3 | ███ |
| 12-06 00:00 | 2 | ██ |
| 12-06 01:00 | 2 | ██ |
| 12-06 02:00 | 2 | ██ |
| 12-06 03:00 | 2 | ██ |
| 12-06 05:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 4.9 |
| where | 96 km SE of Ozernovskiy, Russia |
| when (UTC) | 2026-12-05 13:55:59 |
| depth | 56.2 km |
| coordinates | 50.96, 157.58 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufxa)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.3 |
| where | 9 km WSW of Manhattan Beach, CA |
| felt by | 509 people |
| when (UTC) | 2026-12-05 15:16:19 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41585784)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
