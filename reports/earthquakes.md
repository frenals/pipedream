# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-22 05:36 | 33 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.5 — 54 km W of Atka, Alaska |
| M 4.0-4.9 (light) | 14 | M 4.9 — 176 km SE of Vilyuchinsk, Russia |
| M 2.5-3.9 (minor) | 15 | M 3.7 — 98 km SSW of Atka, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-21 06:00 | 3 | ███ |
| 12-21 07:00 | 3 | ███ |
| 12-21 08:00 | 2 | ██ |
| 12-21 12:00 | 1 | █ |
| 12-21 13:00 | 4 | ████ |
| 12-21 14:00 | 2 | ██ |
| 12-21 16:00 | 3 | ███ |
| 12-21 18:00 | 4 | ████ |
| 12-21 19:00 | 1 | █ |
| 12-21 20:00 | 3 | ███ |
| 12-21 21:00 | 2 | ██ |
| 12-21 23:00 | 1 | █ |
| 12-22 00:00 | 1 | █ |
| 12-22 01:00 | 1 | █ |
| 12-22 02:00 | 1 | █ |
| 12-22 03:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.5 |
| where | 54 km W of Atka, Alaska |
| when (UTC) | 2026-12-21 20:47:04 |
| depth | 118.5 km |
| coordinates | 52.22, -175.0 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7qu)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.7 |
| where | 8 km SSE of Houston, Alaska |
| felt by | 406 people |
| when (UTC) | 2026-12-21 07:34:50 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026zekxnz)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
