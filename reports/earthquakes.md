# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-10 02:25 | 42 | 5 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 6 | M 5.9 — western Indian-Antarctic Ridge |
| M 4.0-4.9 (light) | 17 | M 4.6 — 80 km SSW of Lakatoro, Vanuatu |
| M 2.5-3.9 (minor) | 19 | M 3.9 — 292 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-09 03:00 | 2 | ██ |
| 12-09 04:00 | 4 | ████ |
| 12-09 05:00 | 1 | █ |
| 12-09 06:00 | 1 | █ |
| 12-09 07:00 | 2 | ██ |
| 12-09 09:00 | 4 | ████ |
| 12-09 10:00 | 1 | █ |
| 12-09 11:00 | 5 | █████ |
| 12-09 12:00 | 1 | █ |
| 12-09 14:00 | 2 | ██ |
| 12-09 15:00 | 1 | █ |
| 12-09 16:00 | 4 | ████ |
| 12-09 17:00 | 2 | ██ |
| 12-09 18:00 | 2 | ██ |
| 12-09 19:00 | 1 | █ |
| 12-09 20:00 | 2 | ██ |
| 12-09 21:00 | 1 | █ |
| 12-09 22:00 | 2 | ██ |
| 12-09 23:00 | 2 | ██ |
| 12-10 00:00 | 1 | █ |
| 12-10 01:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.9 |
| where | western Indian-Antarctic Ridge |
| when (UTC) | 2026-12-09 14:49:05 |
| depth | 10 km |
| coordinates | -48.88, 123.71 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uh7x)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.4 |
| where | 4 km WSW of Colma, CA |
| felt by | 5392 people |
| when (UTC) | 2026-12-09 16:06:47 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nc75475941)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
