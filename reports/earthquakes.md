# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-13 03:56 | 52 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 5 | M 5.4 — 199 km NW of Tobelo, Indonesia |
| M 4.0-4.9 (light) | 21 | M 4.9 — 28 km SSW of Mendi, Papua New Guinea |
| M 2.5-3.9 (minor) | 26 | M 3.7 — 234 km WSW of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-12 07:00 | 3 | ███ |
| 12-12 08:00 | 5 | █████ |
| 12-12 09:00 | 2 | ██ |
| 12-12 11:00 | 3 | ███ |
| 12-12 12:00 | 1 | █ |
| 12-12 13:00 | 4 | ████ |
| 12-12 14:00 | 5 | █████ |
| 12-12 15:00 | 4 | ████ |
| 12-12 16:00 | 4 | ████ |
| 12-12 17:00 | 3 | ███ |
| 12-12 18:00 | 2 | ██ |
| 12-12 19:00 | 2 | ██ |
| 12-12 20:00 | 1 | █ |
| 12-12 21:00 | 3 | ███ |
| 12-12 22:00 | 2 | ██ |
| 12-12 23:00 | 1 | █ |
| 12-13 00:00 | 4 | ████ |
| 12-13 01:00 | 2 | ██ |
| 12-13 03:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 199 km NW of Tobelo, Indonesia |
| when (UTC) | 2026-12-12 11:20:40 |
| depth | 51.3 km |
| coordinates | 2.8, 126.57 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5ua)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.9 |
| where | 14 km NNW of Lee Vining, CA |
| felt by | 7 people |
| when (UTC) | 2026-12-12 21:49:02 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75477451)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
