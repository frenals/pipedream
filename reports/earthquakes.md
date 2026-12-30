# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-30 23:22 | 68 | 7 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 1 | M 6.0 — 50 km WNW of San Antonio de los Cobres, Argentina |
| M 5.0-5.9 (moderate) | 5 | M 5.4 — 62 km NNE of Hihifo, Tonga |
| M 4.0-4.9 (light) | 11 | M 4.8 — 232 km ENE of Neiafu, Tonga |
| M 2.5-3.9 (minor) | 51 | M 3.8 — 87 km SSW of Nikolski, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-29 23:00 | 2 | ██ |
| 12-30 01:00 | 2 | ██ |
| 12-30 02:00 | 3 | ███ |
| 12-30 03:00 | 4 | ████ |
| 12-30 04:00 | 2 | ██ |
| 12-30 05:00 | 1 | █ |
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

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 6.0 |
| where | 50 km WNW of San Antonio de los Cobres, Argentina |
| when (UTC) | 2026-12-30 13:08:41 |
| depth | 186.9 km |
| coordinates | -23.98, -66.74 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9d2)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.1 |
| where | 4 km N of Ridgely, Tennessee |
| felt by | 38 people |
| when (UTC) | 2026-12-30 18:00:56 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nm60629806)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
