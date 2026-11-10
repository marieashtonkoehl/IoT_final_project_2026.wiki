Link to decise tool (#58 issue)

Web framework for the API: we use **FastAPI **cause required OpenAPI docs are generated automatically, and it checks incoming JSON automatically. It can run background tasks in the same program and it's Pythons like the others sensors.

Database + dashboard: for the database we use the **InfluxDB** because we have our data is time series: every press and every reading is “a value at a point in time”. Time queries are built in and it runs on the Pi
We use our **own dashboard** because it fits the station exactly. Plant progress, condition level, a map, and “open locker” buttons sit on one page, and Grafana can’t do the control part well. It’s all our own code. 

**Everything runs in Pi**, we don't need another device, we can run it individually

Docker or direct install: we use the **Docker install** cause everything runs on the Raspberry Pi, the database run in Docker containers. Keeping everything on the Pi means the stations work on their own, without depending on a laptop being on and reachable.

Second protocol: we use **MQTT **because it adds publish/subscribe to HTTP’s request-response model. In this way, the device receives commands without asking, and status reaches the dashboard and web page at once.

Auto-start: we use **systemd **because it runs all the time; it's good for auto-start. We also use **crontab **cause we need something that runs only at some points, randomly, when we decide the specific time

Map library: decision for later, only if a map is needed

Alert channel: decision for later

how and if to use Edge AI: decision for later