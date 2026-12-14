# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-14 03:16 | 53 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 7 | M 5.4 — 73 km ENE of Dingxi, China |
| M 4.0-4.9 (light) | 14 | M 4.8 — 150 km W of Houma, Tonga |
| M 2.5-3.9 (minor) | 32 | M 3.8 — Rat Islands, Aleutian Islands, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-13 03:00 | 2 | ██ |
| 12-13 04:00 | 2 | ██ |
| 12-13 05:00 | 1 | █ |
| 12-13 06:00 | 5 | █████ |
| 12-13 07:00 | 3 | ███ |
| 12-13 08:00 | 6 | ██████ |
| 12-13 10:00 | 2 | ██ |
| 12-13 11:00 | 2 | ██ |
| 12-13 12:00 | 2 | ██ |
| 12-13 13:00 | 4 | ████ |
| 12-13 14:00 | 2 | ██ |
| 12-13 16:00 | 1 | █ |
| 12-13 17:00 | 2 | ██ |
| 12-13 18:00 | 2 | ██ |
| 12-13 19:00 | 1 | █ |
| 12-13 20:00 | 2 | ██ |
| 12-13 21:00 | 1 | █ |
| 12-13 22:00 | 3 | ███ |
| 12-13 23:00 | 2 | ██ |
| 12-14 01:00 | 4 | ████ |
| 12-14 02:00 | 3 | ███ |
| 12-14 03:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 73 km ENE of Dingxi, China |
| when (UTC) | 2026-12-13 21:13:20 |
| depth | 10 km |
| coordinates | 35.84, 105.37 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u61t)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.1 |
| where | 12 km NNE of Cabazon, CA |
| felt by | 87 people |
| when (UTC) | 2026-12-13 03:54:47 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41589472)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
