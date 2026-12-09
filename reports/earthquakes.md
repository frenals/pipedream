# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-09 09:42 | 41 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 2 | M 5.4 — 270 km SE of Attu Station, Alaska |
| M 4.0-4.9 (light) | 11 | M 4.7 — Carlsberg Ridge |
| M 2.5-3.9 (minor) | 28 | M 3.8 — 26 km S of Boca de Yuma, Dominican Republic |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-08 10:00 | 3 | ███ |
| 12-08 11:00 | 2 | ██ |
| 12-08 12:00 | 1 | █ |
| 12-08 13:00 | 3 | ███ |
| 12-08 14:00 | 4 | ████ |
| 12-08 15:00 | 3 | ███ |
| 12-08 16:00 | 1 | █ |
| 12-08 17:00 | 2 | ██ |
| 12-08 18:00 | 2 | ██ |
| 12-08 19:00 | 2 | ██ |
| 12-08 20:00 | 3 | ███ |
| 12-08 21:00 | 1 | █ |
| 12-08 22:00 | 3 | ███ |
| 12-08 23:00 | 1 | █ |
| 12-09 01:00 | 2 | ██ |
| 12-09 03:00 | 2 | ██ |
| 12-09 04:00 | 2 | ██ |
| 12-09 06:00 | 1 | █ |
| 12-09 07:00 | 1 | █ |
| 12-09 09:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 270 km SE of Attu Station, Alaska |
| when (UTC) | 2026-12-08 22:13:50 |
| depth | 10 km |
| coordinates | 51.48, 176.45 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh2w)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.9 |
| where | 8 km WSW of Manhattan Beach, CA |
| felt by | 206 people |
| when (UTC) | 2026-12-08 14:28:18 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41587192)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
