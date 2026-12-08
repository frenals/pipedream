# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-08 23:06 | 35 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.4 — 262 km SE of Attu Station, Alaska |
| M 4.0-4.9 (light) | 17 | M 4.9 — 175 km NE of Lospalos, Timor Leste |
| M 2.5-3.9 (minor) | 14 | M 3.7 — 283 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-07 23:00 | 2 | ██ |
| 12-08 00:00 | 2 | ██ |
| 12-08 01:00 | 5 | █████ |
| 12-08 03:00 | 2 | ██ |
| 12-08 04:00 | 1 | █ |
| 12-08 05:00 | 3 | ███ |
| 12-08 06:00 | 2 | ██ |
| 12-08 10:00 | 2 | ██ |
| 12-08 11:00 | 2 | ██ |
| 12-08 14:00 | 2 | ██ |
| 12-08 15:00 | 1 | █ |
| 12-08 16:00 | 1 | █ |
| 12-08 17:00 | 1 | █ |
| 12-08 18:00 | 2 | ██ |
| 12-08 19:00 | 2 | ██ |
| 12-08 20:00 | 3 | ███ |
| 12-08 21:00 | 1 | █ |
| 12-08 22:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 262 km SE of Attu Station, Alaska |
| when (UTC) | 2026-12-08 22:13:51 |
| depth | 10 km |
| coordinates | 51.57, 176.41 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh2w)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.0 |
| where | 8 km WSW of Manhattan Beach, CA |
| felt by | 199 people |
| when (UTC) | 2026-12-08 00:43:46 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41586992)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
