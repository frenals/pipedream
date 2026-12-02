# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-02 10:07 | 48 | 8 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 3 | M 5.3 — 71 km N of Isangel, Vanuatu |
| M 4.0-4.9 (light) | 21 | M 4.8 — 9 km NW of Point MacKenzie, Alaska |
| M 2.5-3.9 (minor) | 24 | M 3.9 — 282 km ESE of Attu Station, Alaska |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-01 10:00 | 3 | ███ |
| 12-01 11:00 | 2 | ██ |
| 12-01 12:00 | 4 | ████ |
| 12-01 15:00 | 4 | ████ |
| 12-01 16:00 | 2 | ██ |
| 12-01 17:00 | 2 | ██ |
| 12-01 18:00 | 1 | █ |
| 12-01 22:00 | 4 | ████ |
| 12-01 23:00 | 2 | ██ |
| 12-02 00:00 | 3 | ███ |
| 12-02 01:00 | 2 | ██ |
| 12-02 02:00 | 8 | ████████ |
| 12-02 03:00 | 1 | █ |
| 12-02 04:00 | 2 | ██ |
| 12-02 05:00 | 1 | █ |
| 12-02 06:00 | 3 | ███ |
| 12-02 07:00 | 2 | ██ |
| 12-02 08:00 | 1 | █ |
| 12-02 09:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.3 |
| where | 71 km N of Isangel, Vanuatu |
| when (UTC) | 2026-12-02 06:02:43 |
| depth | 243.2 km |
| coordinates | -18.9, 169.31 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us6000uezw)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 4.8 |
| where | 9 km NW of Point MacKenzie, Alaska |
| felt by | 2671 people |
| when (UTC) | 2026-12-02 05:09:15 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/aka2026xvdqji)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
