# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-21 03:58 | 45 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 2 | M 5.4 — northern Mid-Atlantic Ridge |
| M 4.0-4.9 (light) | 18 | M 4.9 — 132 km NW of Neiafu, Tonga |
| M 2.5-3.9 (minor) | 25 | M 3.9 — 131 km SE of Perryville, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-20 04:00 | 5 | █████ |
| 12-20 05:00 | 1 | █ |
| 12-20 06:00 | 1 | █ |
| 12-20 07:00 | 1 | █ |
| 12-20 08:00 | 3 | ███ |
| 12-20 09:00 | 4 | ████ |
| 12-20 10:00 | 4 | ████ |
| 12-20 12:00 | 1 | █ |
| 12-20 13:00 | 3 | ███ |
| 12-20 14:00 | 3 | ███ |
| 12-20 15:00 | 3 | ███ |
| 12-20 17:00 | 1 | █ |
| 12-20 18:00 | 1 | █ |
| 12-20 19:00 | 2 | ██ |
| 12-20 20:00 | 3 | ███ |
| 12-20 21:00 | 1 | █ |
| 12-20 22:00 | 1 | █ |
| 12-21 00:00 | 4 | ████ |
| 12-21 01:00 | 3 | ███ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | northern Mid-Atlantic Ridge |
| when (UTC) | 2026-12-20 08:56:45 |
| depth | 10 km |
| coordinates | 45.95, -27.62 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ea)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.3 |
| where | 186 km W of Bandon, Oregon |
| felt by | 4 people |
| when (UTC) | 2026-12-20 06:57:56 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u7ds)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
