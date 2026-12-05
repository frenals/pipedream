# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-05 06:02 | 61 | 7 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 1 | M 6.4 — Fiji region |
| M 5.0-5.9 (moderate) | 3 | M 5.3 — 113 km WNW of Lata, Solomon Islands |
| M 4.0-4.9 (light) | 10 | M 4.9 — 77 km ESE of Pangai, Tonga |
| M 2.5-3.9 (minor) | 47 | M 3.9 — 126 km S of Unalaska, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-04 06:00 | 3 | ███ |
| 12-04 07:00 | 2 | ██ |
| 12-04 08:00 | 3 | ███ |
| 12-04 09:00 | 3 | ███ |
| 12-04 10:00 | 7 | ███████ |
| 12-04 11:00 | 5 | █████ |
| 12-04 12:00 | 2 | ██ |
| 12-04 13:00 | 2 | ██ |
| 12-04 14:00 | 4 | ████ |
| 12-04 15:00 | 1 | █ |
| 12-04 16:00 | 3 | ███ |
| 12-04 18:00 | 3 | ███ |
| 12-04 19:00 | 1 | █ |
| 12-04 21:00 | 1 | █ |
| 12-04 22:00 | 2 | ██ |
| 12-04 23:00 | 4 | ████ |
| 12-05 00:00 | 3 | ███ |
| 12-05 01:00 | 5 | █████ |
| 12-05 02:00 | 1 | █ |
| 12-05 03:00 | 3 | ███ |
| 12-05 04:00 | 2 | ██ |
| 12-05 05:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 6.4 |
| where | Fiji region |
| when (UTC) | 2026-12-04 22:15:57 |
| depth | 575.3 km |
| coordinates | -21.93, -179.59 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufsm)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.5 |
| where | 15 km N of Hamilton City, CA |
| felt by | 112 people |
| when (UTC) | 2026-12-04 15:37:29 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75473631)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
