# Hardware
Raspberry Pi 5 + Grove Base HAT (I2C address 0x08). GPIO is accessed with the Grove library / gpiozero (RPi.GPIO does not work on the Pi 5).

# Sensors and actuators
| Type | Component | Interface | Port / pin / address | Used for |
|---|---|---|---|---|
| Sensor | Red LED push button | Digital GPIO | D5 (GPIO5 LED, GPIO6 button) | Registers a sighting |
| Sensor | Ultrasonic distance sensor v2.0 | Digital GPIO | D22 (GPIO22) | Counts passers-by |
| Sensor | BME280 | I2C | 0x77 (or 0x76) | Temperature, humidity, air pressure |
| Sensor | Light sensor | Analogue (HAT ADC) | A0 | Dark / shade / bright at each press |
| Sensor | Soil moisture | Analogue (HAT ADC) | A2 | Moisture of the planting bed |
| Sensor | SGP30 | I2C | 0x58 | TVOC and estimated CO2 |
| Actuator | LED bar v2.0 | Digital | D18 (GPIO18 data, GPIO19 clock) | Progress towards the next plant |
| Actuator | Servo latch | PWM | GPIO12 | Unlocks the plant locker, locks again after 60 s (`LATCH_RELOCK_SECONDS`) |

Full port list, free ports and wiring notes: [docs/wiring.md](https://github.com/marieashtonkoehl/IoT_final_project_2026/blob/main/docs/wiring.md).

# Tests
One small script per component in `device/tests/`. `test_combined.py` reads all sensors and drives all actuators in one loop (see `device/README.md`).

