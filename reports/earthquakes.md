# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-16 20:47 | 42 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 5 | M 5.7 — Bonin Islands, Japan region |
| M 4.0-4.9 (light) | 12 | M 4.9 — 27 km E of Marihatag, Philippines |
| M 2.5-3.9 (minor) | 25 | M 3.9 — 6 km WSW of Kahaluu-Keauhou, Hawaii |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-15 20:00 | 1 | █ |
| 12-15 22:00 | 6 | ██████ |
| 12-15 23:00 | 2 | ██ |
| 12-16 00:00 | 1 | █ |
| 12-16 01:00 | 1 | █ |
| 12-16 02:00 | 6 | ██████ |
| 12-16 03:00 | 3 | ███ |
| 12-16 04:00 | 1 | █ |
| 12-16 05:00 | 1 | █ |
| 12-16 06:00 | 2 | ██ |
| 12-16 07:00 | 2 | ██ |
| 12-16 08:00 | 1 | █ |
| 12-16 09:00 | 2 | ██ |
| 12-16 10:00 | 3 | ███ |
| 12-16 11:00 | 2 | ██ |
| 12-16 13:00 | 1 | █ |
| 12-16 17:00 | 2 | ██ |
| 12-16 18:00 | 3 | ███ |
| 12-16 19:00 | 1 | █ |
| 12-16 20:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.7 |
| where | Bonin Islands, Japan region |
| when (UTC) | 2026-12-16 01:00:48 |
| depth | 567.1 km |
| coordinates | 27.42, 138.92 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u6fx)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.9 |
| where | 6 km WSW of Kahaluu-Keauhou, Hawaii |
| felt by | 340 people |
| when (UTC) | 2026-12-15 22:24:53 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/hv75085267)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
