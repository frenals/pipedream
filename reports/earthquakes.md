# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-26 04:37 | 52 | 7 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.5 — 199 km N of Palu, Indonesia |
| M 4.0-4.9 (light) | 16 | M 4.9 — 135 km SW of Puerto Madero, Mexico |
| M 2.5-3.9 (minor) | 33 | M 4.0 — 168 km NNW of The Valley, Anguilla |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-25 05:00 | 5 | █████ |
| 12-25 07:00 | 1 | █ |
| 12-25 08:00 | 3 | ███ |
| 12-25 09:00 | 1 | █ |
| 12-25 10:00 | 2 | ██ |
| 12-25 11:00 | 1 | █ |
| 12-25 12:00 | 1 | █ |
| 12-25 13:00 | 1 | █ |
| 12-25 14:00 | 2 | ██ |
| 12-25 15:00 | 6 | ██████ |
| 12-25 16:00 | 7 | ███████ |
| 12-25 17:00 | 4 | ████ |
| 12-25 18:00 | 2 | ██ |
| 12-25 19:00 | 4 | ████ |
| 12-25 20:00 | 1 | █ |
| 12-25 21:00 | 2 | ██ |
| 12-25 22:00 | 1 | █ |
| 12-25 23:00 | 1 | █ |
| 12-26 01:00 | 1 | █ |
| 12-26 02:00 | 4 | ████ |
| 12-26 03:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.5 |
| where | 199 km N of Palu, Indonesia |
| when (UTC) | 2026-12-25 21:52:23 |
| depth | 35 km |
| coordinates | 0.89, 119.93 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8jv)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.5 |
| where | 5 km SW of Alamo, CA |
| felt by | 232 people |
| when (UTC) | 2026-12-25 16:22:26 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75484086)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
