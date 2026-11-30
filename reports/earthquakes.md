# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-11-30 06:13 | 56 | 14 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 2 | M 7.4 — 295 km ESE of Attu Station, Alaska |
| M 5.0-5.9 (moderate) | 8 | M 5.6 — 287 km ESE of Attu Station, Alaska |
| M 4.0-4.9 (light) | 24 | M 4.8 — Rat Islands, Aleutian Islands, Alaska |
| M 2.5-3.9 (minor) | 22 | M 3.5 — 8 km WSW of Hermosa Beach, CA |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 11-29 06:00 | 2 | ██ |
| 11-29 07:00 | 1 | █ |
| 11-29 08:00 | 2 | ██ |
| 11-29 11:00 | 2 | ██ |
| 11-29 12:00 | 2 | ██ |
| 11-29 14:00 | 2 | ██ |
| 11-29 15:00 | 2 | ██ |
| 11-29 16:00 | 1 | █ |
| 11-29 17:00 | 3 | ███ |
| 11-29 19:00 | 1 | █ |
| 11-29 20:00 | 2 | ██ |
| 11-29 21:00 | 3 | ███ |
| 11-29 22:00 | 1 | █ |
| 11-29 23:00 | 1 | █ |
| 11-30 00:00 | 2 | ██ |
| 11-30 01:00 | 1 | █ |
| 11-30 02:00 | 1 | █ |
| 11-30 03:00 | 14 | ██████████████ |
| 11-30 04:00 | 7 | ███████ |
| 11-30 05:00 | 6 | ██████ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 7.4 |
| where | 295 km ESE of Attu Station, Alaska |
| when (UTC) | 2026-11-30 03:07:41 |
| depth | 10 km |
| coordinates | 51.77, 177.15 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee5)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.5 |
| where | 8 km WSW of Hermosa Beach, CA |
| felt by | 741 people |
| when (UTC) | 2026-11-30 00:47:32 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41583048)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
