# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-08 01:17 | 47 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 1 | M 5.0 — 133 km ENE of Diego de Almagro, Chile |
| M 4.0-4.9 (light) | 19 | M 4.9 — 180 km NW of Port-Olry, Vanuatu |
| M 2.5-3.9 (minor) | 27 | M 3.7 — 287 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-07 01:00 | 1 | █ |
| 12-07 02:00 | 2 | ██ |
| 12-07 03:00 | 2 | ██ |
| 12-07 04:00 | 2 | ██ |
| 12-07 05:00 | 2 | ██ |
| 12-07 06:00 | 2 | ██ |
| 12-07 07:00 | 4 | ████ |
| 12-07 08:00 | 3 | ███ |
| 12-07 09:00 | 2 | ██ |
| 12-07 11:00 | 4 | ████ |
| 12-07 12:00 | 2 | ██ |
| 12-07 13:00 | 1 | █ |
| 12-07 14:00 | 3 | ███ |
| 12-07 15:00 | 4 | ████ |
| 12-07 16:00 | 1 | █ |
| 12-07 18:00 | 2 | ██ |
| 12-07 19:00 | 6 | ██████ |
| 12-07 21:00 | 2 | ██ |
| 12-07 22:00 | 1 | █ |
| 12-08 00:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.0 |
| where | 133 km ENE of Diego de Almagro, Chile |
| when (UTC) | 2026-12-07 13:12:14 |
| depth | 106.6 km |
| coordinates | -25.86, -68.85 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ug9m)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.6 |
| where | 9 km WSW of Hermosa Beach, CA |
| felt by | 1721 people |
| when (UTC) | 2026-12-07 22:58:49 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41586944)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
