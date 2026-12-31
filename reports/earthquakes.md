# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-31 05:01 | 63 | 7 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 2 | M 6.0 — 144 km S of Boyolangu, Indonesia |
| M 5.0-5.9 (moderate) | 2 | M 5.4 — 62 km NNE of Hihifo, Tonga |
| M 4.0-4.9 (light) | 14 | M 4.8 — 232 km ENE of Neiafu, Tonga |
| M 2.5-3.9 (minor) | 45 | M 3.8 — 87 km SSW of Nikolski, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-30 06:00 | 1 | █ |
| 12-30 08:00 | 1 | █ |
| 12-30 09:00 | 7 | ███████ |
| 12-30 10:00 | 2 | ██ |
| 12-30 11:00 | 1 | █ |
| 12-30 12:00 | 4 | ████ |
| 12-30 13:00 | 3 | ███ |
| 12-30 14:00 | 3 | ███ |
| 12-30 15:00 | 6 | ██████ |
| 12-30 16:00 | 5 | █████ |
| 12-30 17:00 | 2 | ██ |
| 12-30 18:00 | 4 | ████ |
| 12-30 19:00 | 4 | ████ |
| 12-30 20:00 | 3 | ███ |
| 12-30 21:00 | 7 | ███████ |
| 12-30 22:00 | 1 | █ |
| 12-31 00:00 | 4 | ████ |
| 12-31 02:00 | 3 | ███ |
| 12-31 03:00 | 1 | █ |
| 12-31 04:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 6.0 |
| where | 144 km S of Boyolangu, Indonesia |
| when (UTC) | 2026-12-31 02:17:00 |
| depth | 67 km |
| coordinates | -9.42, 111.83 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9hv)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.2 |
| where | 10 km WSW of Manhattan Beach, CA |
| felt by | 216 people |
| when (UTC) | 2026-12-31 04:30:37 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41382367)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
