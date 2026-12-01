#Hardware

Raspberry Pi 5 + Grove Base HAT (I2C address 0x08). GPIO is accessed with the Grove library / gpiozero (RPi.GPIO does not work on the Pi 5).

## Sensors and actuators

| Type | Component | Interface | Port / pin / address | Used for |
|---|---|---|---|---|
| Sensor | Large LED push button | Digital GPIO | D5 | Registers a sighting |
| Sensor | Ultrasonic distance sensor | Digital GPIO | (add pin) | Counts passers-by |
| Sensor | BME280 | I2C | 0x76 or 0x77 | Temperature, humidity, air pressure |
| Sensor | Light sensor | Analogue (HAT ADC) | A(add channel) | Dark / shade / bright at each press |
| Sensor | Soil moisture | Analogue (HAT ADC) | A(add channel) | Moisture of the planting bed |
| Sensor | SGP30 | I2C | 0x58 | TVOC and estimated CO2 |
| Actuator | LED bar | Digital | D18 | Progress towards the next plant |
| Actuator | Servo latch | PWM | GPIO 12 | Unlocks the plant locker, locks again after 60 s |

## Tests
One small script per component in `device/tests/`. `test_combined.py` reads all sensors and drives all actuators in one loop (see `device/README.md`).

