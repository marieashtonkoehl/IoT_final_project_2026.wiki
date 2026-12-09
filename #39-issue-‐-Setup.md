# Setup

Everything runs on one Raspberry Pi 5: InfluxDB 2 and Mosquitto in Docker, the back end and the device script as systemd services, the Pi status script from cron.

## 1. Get the code
    ssh <user>@<pi-hostname>.local
    git clone https://github.com/marieashtonkoehl/IoT_final_project_2026.git
    cd IoT_final_project_2026

## 2. Python environment
The device script imports the system-installed Grove library, so create the venv with `--system-site-packages`.

    python3 -m venv --system-site-packages .venv
    source .venv/bin/activate
    pip install -r device/requirements.txt
    pip install -r backend/requirements.txt

## 3. Secrets and settings
    cp .env.example .env
    nano .env

Fill in at least: `DB_TOKEN` and `DB_ADMIN_PASSWORD` (generate with `openssl rand -hex 32`), `OPERATOR_USERNAME`, `OPERATOR_PASSWORD_HASH`. 
The other values have start values in `.env.example` (cooldown, daily cap, presses per plant, sensor read intervals, `NIGHT_LIGHT_PCT`).
`.env` is in `.gitignore`. Never commit it: the repository is public.
Optional: `ALERT_TARGET` and `ALERT_TOKEN` for push alerts to the operator's phone (ntfy). Leave empty to turn alerts off.

## 4. Database and broker (Docker)
    ln -s ../.env deploy/.env
    cd deploy
    mkdir -p data/influxdb/data data/influxdb/config data/mosquitto/data data/mosquitto/log
    sudo chown -R 1883:1883 data/mosquitto
    docker compose up -d

- InfluxDB 2: bucket `pollinator`, retention "never".
- Mosquitto: port 1883 bound to 127.0.0.1 (the campus network blocks some outbound ports).

## 5. Start the programs after a reboot
The unit files assume user `haem` and the repo in `/home/haem/IoT_final_project_2026`.

    sudo systemctl enable systemd-time-wait-sync
    sudo cp deploy/pollinator-backend.service deploy/pollinator-device.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now pollinator-backend pollinator-device

The Pi status script runs from cron every 5 minutes (`crontab -e`, see `deploy/README.md`).

Logs: `journalctl -u pollinator-device -f`, or `logs/backend.log` and `logs/device.log` (rotated at 1 MB).

## 6. Open it
- Web page (login): `http://<pi-hostname>.local:8000/`
- API docs (OpenAPI): `http://<pi-hostname>.local:8000/docs`

