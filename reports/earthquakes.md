# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-05 19:52 | 49 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 2 | M 6.4 — Fiji region |
| M 5.0-5.9 (moderate) | 0 | - |
| M 4.0-4.9 (light) | 18 | M 4.9 — 96 km SE of Ozernovskiy, Russia |
| M 2.5-3.9 (minor) | 29 | M 3.9 — 272 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-04 21:00 | 1 | █ |
| 12-04 22:00 | 2 | ██ |
| 12-04 23:00 | 4 | ████ |
| 12-05 00:00 | 2 | ██ |
| 12-05 01:00 | 5 | █████ |
| 12-05 02:00 | 1 | █ |
| 12-05 03:00 | 3 | ███ |
| 12-05 04:00 | 2 | ██ |
| 12-05 05:00 | 2 | ██ |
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
| 12-05 18:00 | 1 | █ |
| 12-05 19:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 6.4 |
| where | Fiji region |
| when (UTC) | 2026-12-04 22:15:57 |
| depth | 571 km |
| coordinates | -21.83, -179.64 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufsm)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.3 |
| where | 9 km WSW of Manhattan Beach, CA |
| felt by | 492 people |
| when (UTC) | 2026-12-05 15:16:19 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41585784)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
