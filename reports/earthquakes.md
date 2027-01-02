# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2027-01-02 04:52 | 38 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 4 | M 5.4 — 80 km WNW of Kirakira, Solomon Islands |
| M 4.0-4.9 (light) | 11 | M 4.9 — 19 km NNE of Nanxi, China |
| M 2.5-3.9 (minor) | 23 | M 3.9 — Rat Islands, Aleutian Islands, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 01-01 05:00 | 2 | ██ |
| 01-01 06:00 | 2 | ██ |
| 01-01 07:00 | 4 | ████ |
| 01-01 08:00 | 3 | ███ |
| 01-01 10:00 | 1 | █ |
| 01-01 13:00 | 2 | ██ |
| 01-01 14:00 | 3 | ███ |
| 01-01 16:00 | 1 | █ |
| 01-01 17:00 | 1 | █ |
| 01-01 19:00 | 3 | ███ |
| 01-01 20:00 | 3 | ███ |
| 01-01 21:00 | 6 | ██████ |
| 01-01 22:00 | 4 | ████ |
| 01-01 23:00 | 2 | ██ |
| 01-02 02:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.4 |
| where | 80 km WNW of Kirakira, Solomon Islands |
| when (UTC) | 2027-01-01 22:43:33 |
| depth | 48.9 km |
| coordinates | -10.24, 161.22 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u9tn)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.0 |
| where | 8 km WSW of Hermosa Beach, CA |
| felt by | 222 people |
| when (UTC) | 2027-01-01 22:45:01 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/ci41382863)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
