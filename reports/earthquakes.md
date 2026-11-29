# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-11-29 19:55 | 54 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 9 | M 5.4 — 170 km NW of Tobelo, Indonesia |
| M 4.0-4.9 (light) | 14 | M 4.9 — 182 km NW of Tobelo, Indonesia |
| M 2.5-3.9 (minor) | 31 | M 4.0 — 7 km WSW of Manhattan Beach, CA |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 11-28 20:00 | 4 | ████ |
| 11-28 21:00 | 5 | █████ |
| 11-28 22:00 | 4 | ████ |
| 11-28 23:00 | 5 | █████ |
| 11-29 00:00 | 3 | ███ |
| 11-29 01:00 | 3 | ███ |
| 11-29 02:00 | 4 | ████ |
| 11-29 03:00 | 1 | █ |
| 11-29 04:00 | 6 | ██████ |
| 11-29 05:00 | 2 | ██ |
| 11-29 06:00 | 2 | ██ |
| 11-29 07:00 | 1 | █ |
| 11-29 08:00 | 2 | ██ |
| 11-29 11:00 | 2 | ██ |
| 11-29 12:00 | 2 | ██ |
| 11-29 14:00 | 2 | ██ |
| 11-29 15:00 | 2 | ██ |
| 11-29 16:00 | 1 | █ |
| 11-29 17:00 | 3 | ███ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 170 km NW of Tobelo, Indonesia |
| when (UTC) | 2026-11-29 01:30:50 |
| depth | 35 km |
| coordinates | 2.73, 126.85 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ue8i)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.0 |
| where | 5 km WSW of Hermosa Beach, CA |
| felt by | 2377 people |
| when (UTC) | 2026-11-29 04:08:59 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41582168)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
