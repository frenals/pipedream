# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-28 21:58 | 39 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 7 | M 5.6 — 295 km E of Levuka, Fiji |
| M 4.0-4.9 (light) | 14 | M 4.9 — Fiji region |
| M 2.5-3.9 (minor) | 18 | M 3.4 — 99 km NNW of Charlotte Amalie, U.S. Virgin Islands |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-27 22:00 | 3 | ███ |
| 12-27 23:00 | 1 | █ |
| 12-28 00:00 | 6 | ██████ |
| 12-28 01:00 | 2 | ██ |
| 12-28 02:00 | 4 | ████ |
| 12-28 06:00 | 1 | █ |
| 12-28 07:00 | 4 | ████ |
| 12-28 08:00 | 1 | █ |
| 12-28 10:00 | 1 | █ |
| 12-28 11:00 | 4 | ████ |
| 12-28 12:00 | 1 | █ |
| 12-28 13:00 | 2 | ██ |
| 12-28 14:00 | 3 | ███ |
| 12-28 15:00 | 1 | █ |
| 12-28 17:00 | 2 | ██ |
| 12-28 18:00 | 1 | █ |
| 12-28 19:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.6 |
| where | 295 km E of Levuka, Fiji |
| when (UTC) | 2026-12-28 07:08:44 |
| depth | 618.7 km |
| coordinates | -17.99, -177.9 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8z1)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.9 |
| where | 3 km NE of San Ramon, CA |
| felt by | 74 people |
| when (UTC) | 2026-12-28 00:10:02 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75484881)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
