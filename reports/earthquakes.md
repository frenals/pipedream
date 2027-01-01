# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2027-01-01 19:27 | 27 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 2 | M 5.1 — Macquarie Island region |
| M 4.0-4.9 (light) | 6 | M 4.8 — 92 km SSE of Lakatoro, Vanuatu |
| M 2.5-3.9 (minor) | 19 | M 3.9 — 87 km WNW of Coquimbo, Chile |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 01-01 01:00 | 2 | ██ |
| 01-01 02:00 | 1 | █ |
| 01-01 03:00 | 1 | █ |
| 01-01 04:00 | 1 | █ |
| 01-01 05:00 | 1 | █ |
| 01-01 06:00 | 2 | ██ |
| 01-01 07:00 | 4 | ████ |
| 01-01 08:00 | 3 | ███ |
| 01-01 10:00 | 1 | █ |
| 01-01 14:00 | 3 | ███ |
| 01-01 16:00 | 1 | █ |
| 01-01 17:00 | 1 | █ |
| 12-31 19:00 | 1 | █ |
| 12-31 20:00 | 2 | ██ |
| 12-31 22:00 | 2 | ██ |
| 12-31 23:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.1 |
| where | Macquarie Island region |
| when (UTC) | 2027-01-01 06:44:49 |
| depth | 10 km |
| coordinates | -57.37, 157.41 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9qg)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 2.6 |
| where | 28 km WSW of Anchorage, Alaska |
| felt by | 3 people |
| when (UTC) | 2027-01-01 16:35:06 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2027abheul)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
