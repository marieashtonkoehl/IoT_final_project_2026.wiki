# Full-cycle test (#49)

**Tested on:** 2026-12-09  
**Tested by:** Hannah (hk2505)  
**Version:** `main` @ `4ede010` on the Raspberry Pi 5 (`192.168.1.44`)  
**Result:** all tests passed, no bugs found.

## Setup for the test

| Setting | Value | Set in |
|---|---|---|
| Cooldown | 1 s | Operations tab (`.env`: 10 s) |
| Daily press limit | 500 | Operations tab (`.env`: 50) |
| Presses per plant | 3 | Operations tab (`.env`: 10) |
| Latch relock | 10 s | `.env` `LATCH_RELOCK_SECONDS` |
| Sensor read intervals | 10 s (all sensors) | `.env` `READ_INTERVAL_*` |
| Night mode limit | 10 % light | default (`NIGHT_LIGHT_PCT` not set) |
| SGP30 first baseline save | 60 min | `.env` `SGP30_FIRST_SAVE_MINUTES` |
| Push alerts | ntfy, topic set | `.env` `ALERT_TARGET` |

Values set in the Operations tab win over `.env`.

## Before the test

| Check | Result |
|---|---|
| Undervoltage (`vcgencmd get_throttled`) | `throttled=0x0` |
| I2C (`i2cdetect -y 1`) | `0x08` (HAT ADC) and `0x76` (BME280) found; the SGP30 (`0x58`) does not show in `i2cdetect`, which is normal |
| Services after restart | `pollinator-backend` and `pollinator-device` active |
| Back-end unit tests (`pytest`) | 455 passed |
| Device unit tests (`pytest device/unit_tests`) | 49 passed |

## Results

| ID | Test | Expected | Result | Note |
|---|---|---|---|---|
| A1 | All sensors start | all OK in `device.log` | OK | I2C bus, HAT ADC, BME280, SGP30, button, button LED, ultrasonic, LED bar, servo |
| A2 | SGP30 baseline | restored + humidity compensation | OK | "baseline restored (eCO2 0x8A81, TVOC 0x91C6)", compensation 13.1 g/m³ |
| A3 | `/health` | ok | OK | `{"status":"ok"}` |
| A4 | `/docs` | API version 1.0.0 | OK | "Pollinator Station API 1.0.0, OAS 3.1" |
| A5 | `/status` | online, locked | OK | `"online":true`, `"locker":"locked"` |
| B1 | One press | LED +1, page +1 within 5 s | OK | |
| B2 | Plant earned | unlock, "Plant earned!" alert | OK | |
| B3 | Relock | locked after 10 s, bar 0, plants +1 | OK | |
| B4 | Report 24 h | sightings and plants correct | OK | |
| C1 | Cooldown | 2nd press rejected | OK | |
| C2 | Daily cap | press rejected | OK | tested with limit 7 |
| C3 | Presses per plant | applies from the next plant | OK | 3 → 5: the round in progress still needed 3, the next one 5. Pressing quickly right after a plant looks confusing: the latch relocks 10 s after opening, and an unlock while the locker is still open is ignored. Retested slowly: correct. |
| C4 | Night mode on | LEDs off, press not counted | OK | presses are ignored and not sent, so there is no "rejected" blink either |
| C5 | Night mode off / settings | bar back with level | OK | Every settings change was stored (back-end log and action log). "Saved." / "Nothing changed." refer to the stored value, not to the round in progress. |
| D1 | Dashboard live values | plausible, current time | OK | |
| D2 | 24 h / 7 d / 30 d | charts + report change | OK | |
| D3 | Weather + air quality | values, time, credits | OK | |
| D4 | Map | station, planned sites, parks | OK | |
| D5 | The station tab | live numbers, 12 points | OK | locker (8) = compartment, servo latch (9) = its lock |
| D6 | `?demo` | all tabs filled | OK | |
| D7 | Phone | readable | OK | several people can be logged in at the same time (own session each; the last save wins) |
| D8 | Browser console | no errors | not tested | no keyboard available; in Firefox: ☰ → More tools → Web Developer Tools → Console |
| E1 | `/settings` without login | 401 | OK | `401` |
| E2 | Wrong username / password | error message | OK | |
| E3 | Login | panel visible | OK | |
| E4 | Manual unlock | opens, logged, progress unchanged | OK | the browser asks for confirmation first |
| E5 | Pi health | plausible values | OK | |
| E6 | Logout | login form again | OK | also after reload |
| E7 | `POST /presses` from the laptop | refused | OK | `403` |
| F1 | Station offline alert | alert + "offline" | OK | Alert arrived in the ntfy app, but not as a push message: the phone was in energy-saving mode. "Station: offline" shown in the status row and the Pi health card. |
| F2 | Station back online | online | OK | no "back online" alert, on purpose: alerts are sent when a problem starts |
| F3 | Pi too hot alert | alert + Pi health card | OK | tested with a fake `pi_health` message (82 °C) |
| F4 | Soil dry alert | alert + water reminder | OK | |
| F5 | Unlock failed alert | alert, locker closed | OK | the LED bar does not update while the broker is down (LED commands go over MQTT) |
| F6 | Manual unlock after the broker is back | opens | OK | LED bar off afterwards: correct, the new round starts at 0 |
| G1 | Back end down | offline pattern, presses buffered | OK | LED bar offline pattern, presses in `data/offline_buffer.csv`; the web page can't be loaded, because the back end also serves it |
| G2 | Back end back | buffer sent | OK | dry-soil alert again (the sensor was not in soil) |
| G3 | Device script killed | restarts, latch locked, baseline restored | OK | running again after a few seconds |
| G4 | Reboot / power loss | everything starts by itself | OK | dry-soil alert again after the restart (alert memory starts empty) |
| G5 | Undervoltage after start | 0x0 | OK | `throttled=0x0` |

## Bugs found

None. All observations above are intended behaviour or come from the phone settings, not from the station.

## Notes for the demo

- After a plant, wait until the locker has closed again (10 s) before pressing for the next one.
- On the phones, exclude the ntfy app from battery optimisation, so alerts arrive as push messages.
- Put the soil sensor in damp soil, otherwise the dry-soil alert comes after every restart.