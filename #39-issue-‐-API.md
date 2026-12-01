# API
FastAPI back end. Base URL: `http://<pi-hostname>.local:8000`. Full interactive docs: `/docs` (OpenAPI). Message formats and database fields: [data-model.md](https://github.com/marieashtonkoehl/IoT_final_project_2026/blob/main/docs/data-model.md).

# Used by the device script
| Method | Path | What it does |
|---|---|---|
| POST | /presses | One button press with all readings. Returns result and progress |
| POST | /readings | Timed sensor readings and passer-by count |

Example `POST /presses`:

    {
      "station_id": "deusto-ria-01",
      "timestamp": "2026-11-20T11:42:05Z",
      "press_id": "3f6c2a9e-8b1d-4e7a-9c55-0d2b7e41a6f3",
      "temperature_c": 17.4, "humidity_pct": 62.0, "light_pct": 71.3,
      "pressure_hpa": 1016.8, "soil_moisture_pct": 38.5,
      "tvoc_ppb": 120, "eco2_ppm": 450, "motion_count_10min": 14
    }

Response: `{ "result": "accepted", "count": 7, "presses_per_plant": 10 }`
`result` is `accepted`, `cooldown` or `daily_cap`. A failed sensor sends `null`, not 0.

# Used by the web page (login required, except /health)
| Method | Path | Returns / does |
|---|---|---|
| GET | /health | Back end is running |
| POST | /login, /logout | Shared login / logout |
| GET | /status | Progress, last press, presses today, station and locker state |
| GET | /conditions | Latest value of every sensor + good / fair / poor level |
| GET | /presses/summary?group=day\|hour&from=&to= | Presses per day or hour, by result |
| GET | /history/{field}?from=&to=&every= | Time series of one sensor field |
| GET | /footfall?from=&to= | Passer-by counts |
| GET | /rewards?from=&to= | Unlocks |
| GET | /pi-status | CPU temperature, load, disk |
| GET | /report | Averages, medians, trends |
| GET / PUT | /settings | Cooldown, daily cap, presses per plant |
| POST | /locker/unlock | Manual unlock |

`from` / `to` are ISO 8601 UTC timestamps. Paths may still change: `/docs` is the reference.

# MQTT (local Mosquitto, port 1883 on 127.0.0.1)
Presses and readings use REST. MQTT carries only status and commands.

| Topic | From → to | Content | QoS | Retained |
|---|---|---|---|---|
| pollinator/<station_id>/status | device → back end | Online state, locker (also the last will) | 0 | yes |
| pollinator/<station_id>/pi_health | Pi status script → back end | CPU temp, load, disk | 0 | no |
| pollinator/<station_id>/cmd/led | back end → device | Set LED bar level | 1 | no |
| pollinator/<station_id>/cmd/unlock | back end → device | Unlock the locker | 1 | no |

Example `cmd/led`: `{ "command_id": "c-3f2b...", "timestamp": "2026-11-20T11:42:06Z", "level": 7, "max": 10 }`