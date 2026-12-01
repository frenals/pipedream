# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-01 01:04 | 152 | 17 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 3 | M 7.4 — 295 km ESE of Attu Station, Alaska |
| M 5.0-5.9 (moderate) | 14 | M 5.6 — 287 km ESE of Attu Station, Alaska |
| M 4.0-4.9 (light) | 73 | M 4.9 — 296 km ESE of Attu Station, Alaska |
| M 2.5-3.9 (minor) | 62 | M 3.9 — 289 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 11-30 01:00 | 1 | █ |
| 11-30 02:00 | 2 | ██ |
| 11-30 03:00 | 17 | █████████████████ |
| 11-30 04:00 | 13 | █████████████ |
| 11-30 05:00 | 15 | ███████████████ |
| 11-30 06:00 | 12 | ████████████ |
| 11-30 07:00 | 16 | ████████████████ |
| 11-30 08:00 | 7 | ███████ |
| 11-30 09:00 | 7 | ███████ |
| 11-30 10:00 | 9 | █████████ |
| 11-30 11:00 | 6 | ██████ |
| 11-30 12:00 | 4 | ████ |
| 11-30 13:00 | 8 | ████████ |
| 11-30 14:00 | 4 | ████ |
| 11-30 15:00 | 9 | █████████ |
| 11-30 16:00 | 2 | ██ |
| 11-30 17:00 | 2 | ██ |
| 11-30 18:00 | 3 | ███ |
| 11-30 19:00 | 6 | ██████ |
| 11-30 20:00 | 3 | ███ |
| 11-30 21:00 | 3 | ███ |
| 11-30 23:00 | 3 | ███ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 7.4 |
| where | 295 km ESE of Attu Station, Alaska |
| when (UTC) | 2026-11-30 03:07:41 |
| depth | 10 km |
| coordinates | 51.77, 177.15 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uee5)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.4 |
| where | 18 km SE of Silver Springs, Nevada |
| felt by | 750 people |
| when (UTC) | 2026-11-30 18:01:30 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nn00927657)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
