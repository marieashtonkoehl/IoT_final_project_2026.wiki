docs/architecture.md 
docs/data-model.md

# Link to decise tool (#58 issue)

Web framework for the API: we use **FastAPI **cause required OpenAPI docs are generated automatically, and it checks incoming JSON automatically. It can run background tasks in the same program and it's Pythons like the others sensors.

Database + dashboard: for the database we use the **InfluxDB** because we have our data is time series: every press and every reading is “a value at a point in time”. Time queries are built in and it runs on the Pi
We use our **own dashboard** with Apache ECharts because it fits the station exactly. Plant progress, condition level, a map, and “open locker” buttons sit on one page, and Grafana can’t do the control part well. It’s all our own code. 

**Everything runs in Pi**, we don't need another device, we can run it individually

Docker or direct install: we use the **Docker install** cause everything runs on the Raspberry Pi, the database run in Docker containers. Keeping everything on the Pi means the stations work on their own, without depending on a laptop being on and reachable.

Second protocol: we use **MQTT** because it adds publish/subscribe to HTTP’s request-response model. In this way, the device receives commands without asking, and status reaches the dashboard and web page at once.

Auto-start: we use **systemd** because it runs continuously; it's good for auto-start. We also use **crontab** cause we need something that runs only at some points, randomly, when we decide the specific time

Map library: **Leaflet** with OpenStreetMap tiles, shipped in the repo (no CDN) (#46)

Alert channel: **ntfy** push notifications to the operator's phone (#42)

Edge AI: **not in the MVP** (#48 closed as not planned)

# **New Decisions 12 Nov**: 
- Data (presses + periodic readings) goes over REST: POST /presses, POST /readings
- MQTT only for station status, Pi health and commands (cmd/led, cmd/unlock)
- FastAPI listens to MQTT; the web page only talks to FastAPI, never to the broker
- FastAPI also serves the web page (frontend/)
- Mosquitto runs in Docker (same compose.yaml as InfluxDB), port bound to 127.0.0.1
- Device script = systemd (runs all the time); cron only for the Pi status script (every 5 min)
- MQTT QoS 0 for status/health, QoS 1 for commands; station status retained, commands never retained
- One InfluxDB bucket pollinator, retention "never" (keep all data for now)
- Web page for operators AND partners, one shared login (password hashed in .env); action log = what + when
- Rejected presses stored (result = accepted / cooldown / daily_cap) 
- Latch locks itself again after 60 s; no "plant taken" detection in the MVP
- Charts: default range last 24 h (picker 24 h / 7 d / 30 d); page refreshes every 10 s
- station_id = deusto-ria-01

# **New decisions 26/11 about #67 issue**
Temperature & Humidity Sensor: Dropped from the hardware setup. We will exclusively use the BME280 barometer, as it already measures temperature and humidity and keeping both would be redundant.

Offline Behaviour: If FastAPI or the broker is unreachable, the device script will save button presses locally in a small file (upgrading our current in-memory storage) and sync them later with their original timestamps, while the LED bar displays an error pattern.

Feedback for Rejected Presses: The LED bar will blink briefly whenever a button press is blocked due to cooldown or daily cap limits, giving immediate visual feedback to visitors.

Cooldown & Daily Cap Logic: Cooldowns and daily caps apply globally without user identification to prioritize visitor privacy over individual fairness. With a 5-minute cooldown, a group gets one shared press to experience together. Since operators can easily adjust these values via the web interface at any time, default starting values require no strict upfront commitment.

