# API
FastAPI back end. Base URL: `http://<pi-hostname>.local:8000`. Full interactive docs: `/docs` (OpenAPI). Message formats and database fields: [data-model.md](https://github.com/marieashtonkoehl/IoT_final_project_2026/blob/main/docs/data-model.md).

# Used by the device script
| Method | Path | What it does |
|---|---|---|
| POST | /presses | One button press with all readings. Returns result and progress |
| POST | /readings | Timed sensor readings and passer-by count |

Both only accept requests from the Pi itself (127.0.0.1); from any other computer they answer `403`.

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

# Used by the web page
| Method | Path | Login | Returns / does |
|---|---|---|---|
| GET | /health | no | Back end is running |
| GET | /status | no | Progress, last press, presses today, station and locker state |
| GET | /conditions | no | Latest value of every sensor + good / fair / poor level |
| GET | /api/dashboard | no | Live readings, presses per day, conditions over time |
| GET | /report | no | Averages, medians, weekly trend |
| GET | /pi-status | no | CPU temperature, load, disk |
| GET | /air-quality | no | Outdoor air quality near Deusto (Open Data Euskadi) |
| GET | /weather | no | Outdoor weather (Open-Meteo) |
| POST | /login, /logout | – | Shared login / logout |
| GET | /session | – | Am I logged in? |
| GET / PUT | /settings | yes | Cooldown, daily cap, presses per plant |
| POST | /locker/unlock | yes | Manual unlock |
| GET | /operator-actions | yes | Latest operator actions (settings changes, manual unlocks) |

Read-only endpoints are open in the MVP: they only return sensor values and counts, no personal data. Everything that changes the station needs the login.

Full reference with all fields: `/docs` on the Pi, or [docs/openapi.json](https://github.com/marieashtonkoehl/IoT_final_project_2026/blob/main/docs/openapi.json) in the repo.