# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-03 14:30 | 48 | 6 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 10 | M 5.7 — 262 km WSW of Adak, Alaska |
| M 4.0-4.9 (light) | 12 | M 4.9 — Mariana Islands region |
| M 2.5-3.9 (minor) | 26 | M 3.8 — 286 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-02 14:00 | 2 | ██ |
| 12-02 15:00 | 3 | ███ |
| 12-02 16:00 | 6 | ██████ |
| 12-02 17:00 | 2 | ██ |
| 12-02 18:00 | 5 | █████ |
| 12-02 19:00 | 3 | ███ |
| 12-02 20:00 | 3 | ███ |
| 12-02 21:00 | 2 | ██ |
| 12-02 22:00 | 3 | ███ |
| 12-02 23:00 | 1 | █ |
| 12-03 00:00 | 2 | ██ |
| 12-03 01:00 | 2 | ██ |
| 12-03 02:00 | 4 | ████ |
| 12-03 03:00 | 1 | █ |
| 12-03 04:00 | 1 | █ |
| 12-03 07:00 | 2 | ██ |
| 12-03 08:00 | 1 | █ |
| 12-03 09:00 | 1 | █ |
| 12-03 10:00 | 1 | █ |
| 12-03 11:00 | 1 | █ |
| 12-03 12:00 | 2 | ██ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.7 |
| where | 262 km WSW of Adak, Alaska |
| when (UTC) | 2026-12-03 10:59:48 |
| depth | 18.0 km |
| coordinates | 51.16, 179.76 |
| tsunami flag | yes |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000ufaf)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.6 |
| where | 64 km N of Chickaloon, Alaska |
| felt by | 350 people |
| when (UTC) | 2026-12-02 15:46:03 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026xvywrc)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
