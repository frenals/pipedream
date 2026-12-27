# Earthquake monitor

Every earthquake on Earth of magnitude 2.5 or greater in the last 24 hours, straight from the USGS real-time Feed API.

| generated (UTC) | events | busiest hour |
| --- | --- | --- |
| 2026-12-27 04:22 | 29 | 4 quakes |

## By magnitude band

| band | events | strongest |
| --- | --- | --- |
| M 6.0+   (strong) | 0 | - |
| M 5.0-5.9 (moderate) | 6 | M 5.5 — 190 km SSE of Baubau, Indonesia |
| M 4.0-4.9 (light) | 7 | M 4.9 — Mid-Indian Ridge |
| M 2.5-3.9 (minor) | 16 | M 3.7 — 2 km SSE of Ridgely, Tennessee |

## Events per UTC hour

| hour (UTC) | events | histogram |
| --- | --- | --- |
| 12-26 05:00 | 2 | ██ |
| 12-26 06:00 | 1 | █ |
| 12-26 07:00 | 2 | ██ |
| 12-26 08:00 | 4 | ████ |
| 12-26 10:00 | 1 | █ |
| 12-26 11:00 | 1 | █ |
| 12-26 14:00 | 2 | ██ |
| 12-26 15:00 | 2 | ██ |
| 12-26 16:00 | 1 | █ |
| 12-26 18:00 | 1 | █ |
| 12-26 21:00 | 4 | ████ |
| 12-26 22:00 | 3 | ███ |
| 12-27 00:00 | 1 | █ |
| 12-27 02:00 | 1 | █ |
| 12-27 03:00 | 2 | ██ |
| 12-27 04:00 | 1 | █ |

## Strongest quake in the window

| field | value |
| --- | --- |
| magnitude | M 5.5 |
| where | 190 km SSE of Baubau, Indonesia |
| when (UTC) | 2026-12-26 21:08:37 |
| depth | 639.4 km |
| coordinates | -6.95, 123.47 |
| tsunami flag | no |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/us7000u8pf)

## Most reported as felt

| field | value |
| --- | --- |
| magnitude | M 3.7 |
| where | 2 km SSE of Ridgely, Tennessee |
| felt by | 269 people |
| when (UTC) | 2026-12-26 10:10:51 |

[USGS event page](https://earthquake.usgs.gov/earthquakes/eventpage/nm60629736)

---
Gathered by [PipeDream](https://github.com/frenals/PipeDream) from the [USGS Feed API](https://earthquake.usgs.gov/fdsnws/event/1/). Refreshed every 12 hours by GitHub Actions.
