# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-29 05:56 | 36 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 6 | M 5.6 — 295 km E of Levuka, Fiji |
| M 4.0-4.9 (light) | 11 | M 4.9 — Fiji region |
| M 2.5-3.9 (minor) | 19 | M 3.4 — 99 km NNW of Charlotte Amalie, U.S. Virgin Islands |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-28 06:00 | 1 | █ |
| 12-28 07:00 | 5 | █████ |
| 12-28 08:00 | 2 | ██ |
| 12-28 10:00 | 1 | █ |
| 12-28 11:00 | 4 | ████ |
| 12-28 12:00 | 3 | ███ |
| 12-28 13:00 | 2 | ██ |
| 12-28 14:00 | 3 | ███ |
| 12-28 15:00 | 1 | █ |
| 12-28 17:00 | 2 | ██ |
| 12-28 18:00 | 1 | █ |
| 12-28 19:00 | 2 | ██ |
| 12-28 21:00 | 1 | █ |
| 12-28 23:00 | 2 | ██ |
| 12-29 00:00 | 1 | █ |
| 12-29 01:00 | 2 | ██ |
| 12-29 02:00 | 1 | █ |
| 12-29 04:00 | 1 | █ |
| 12-29 05:00 | 1 | █ |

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
| magnitude | M 3.1 |
| where | 10 km SSE of Midland, Texas |
| felt by | 33 people |
| when (UTC) | 2026-12-28 14:22:26 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/tx2026zntsph)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
