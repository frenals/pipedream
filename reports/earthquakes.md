# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-25 18:20 | 34 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 2 | M 5.1 — 173 km ESE of Gizo, Solomon Islands |
| M 4.0-4.9 (light) | 10 | M 4.9 — 135 km SW of Puerto Madero, Mexico |
| M 2.5-3.9 (minor) | 22 | M 3.7 — 40 km E of Yakutat, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-24 18:00 | 1 | █ |
| 12-24 19:00 | 1 | █ |
| 12-24 21:00 | 1 | █ |
| 12-24 23:00 | 1 | █ |
| 12-25 01:00 | 1 | █ |
| 12-25 02:00 | 1 | █ |
| 12-25 03:00 | 2 | ██ |
| 12-25 04:00 | 1 | █ |
| 12-25 05:00 | 5 | █████ |
| 12-25 07:00 | 1 | █ |
| 12-25 08:00 | 3 | ███ |
| 12-25 09:00 | 1 | █ |
| 12-25 10:00 | 1 | █ |
| 12-25 11:00 | 1 | █ |
| 12-25 14:00 | 1 | █ |
| 12-25 15:00 | 5 | █████ |
| 12-25 16:00 | 5 | █████ |
| 12-25 17:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.1 |
| where | 173 km ESE of Gizo, Solomon Islands |
| when (UTC) | 2026-12-25 09:16:36 |
| depth | 10 km |
| coordinates | -8.98, 158.15 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8fv)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.5 |
| where | 5 km SW of Alamo, CA |
| felt by | 183 people |
| when (UTC) | 2026-12-25 16:22:26 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75484086)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
