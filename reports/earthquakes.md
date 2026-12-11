# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-11 05:18 | 38 | 3 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.2 — 8 km NNW of Minto, Alaska |
| M 4.0-4.9 (light) | 13 | M 4.9 — 110 km E of Gualaquiza, Ecuador |
| M 2.5-3.9 (minor) | 22 | M 3.8 — 235 km WSW of Adak, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-10 05:00 | 3 | ███ |
| 12-10 06:00 | 2 | ██ |
| 12-10 07:00 | 2 | ██ |
| 12-10 08:00 | 1 | █ |
| 12-10 09:00 | 1 | █ |
| 12-10 10:00 | 1 | █ |
| 12-10 11:00 | 3 | ███ |
| 12-10 12:00 | 1 | █ |
| 12-10 13:00 | 1 | █ |
| 12-10 16:00 | 3 | ███ |
| 12-10 18:00 | 2 | ██ |
| 12-10 19:00 | 2 | ██ |
| 12-10 20:00 | 1 | █ |
| 12-10 21:00 | 2 | ██ |
| 12-10 23:00 | 1 | █ |
| 12-11 00:00 | 3 | ███ |
| 12-11 01:00 | 2 | ██ |
| 12-11 02:00 | 3 | ███ |
| 12-11 03:00 | 2 | ██ |
| 12-11 04:00 | 1 | █ |
| 12-11 05:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.2 |
| where | 8 km NNW of Minto, Alaska |
| when (UTC) | 2026-12-11 05:00:45 |
| depth | 5 km |
| coordinates | 65.22, -149.42 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026yltogv)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 5.2 |
| where | 8 km NNW of Minto, Alaska |
| felt by | 784 people |
| when (UTC) | 2026-12-11 05:00:45 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026yltogv)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
