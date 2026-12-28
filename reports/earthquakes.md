# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-28 04:50 | 44 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 7 | M 5.8 — 234 km WSW of Kavieng, Papua New Guinea |
| M 4.0-4.9 (light) | 16 | M 4.9 — 31 km WNW of Fry, Greece |
| M 2.5-3.9 (minor) | 21 | M 3.8 — 3 km W of Aguas Buenas, Puerto Rico |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-27 05:00 | 2 | ██ |
| 12-27 06:00 | 2 | ██ |
| 12-27 07:00 | 1 | █ |
| 12-27 08:00 | 2 | ██ |
| 12-27 09:00 | 2 | ██ |
| 12-27 10:00 | 1 | █ |
| 12-27 11:00 | 2 | ██ |
| 12-27 12:00 | 1 | █ |
| 12-27 13:00 | 2 | ██ |
| 12-27 15:00 | 1 | █ |
| 12-27 18:00 | 4 | ████ |
| 12-27 20:00 | 3 | ███ |
| 12-27 21:00 | 5 | █████ |
| 12-27 22:00 | 3 | ███ |
| 12-27 23:00 | 1 | █ |
| 12-28 00:00 | 6 | ██████ |
| 12-28 01:00 | 2 | ██ |
| 12-28 02:00 | 4 | ████ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.8 |
| where | 234 km WSW of Kavieng, Papua New Guinea |
| when (UTC) | 2026-12-27 21:43:33 |
| depth | 10 km |
| coordinates | -3.5, 148.9 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8wl)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.9 |
| where | 3 km NE of San Ramon, CA |
| felt by | 73 people |
| when (UTC) | 2026-12-28 00:10:02 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75484881)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
