# ESP32 Temperature Logger — Week 1 starter files

## Goal
Read temperature and humidity from a DHT22 sensor and print both values to the Serial Monitor every 2 seconds.

## Files
- `sketch.ino` — Arduino code for ESP32 + DHT22. It checks for failed reads (`NaN`).
- `diagram.json` — Wokwi circuit layout using GPIO 15 for the DHT22 data pin.

## Wiring
| DHT22 pin | ESP32 pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA / DATA | GPIO 15 |
| NC | Leave unconnected |

For a bare DHT22 on physical hardware, add a 10 kΩ pull-up resistor between DATA and 3V3. Wokwi and many 3-pin sensor modules do not need a separate resistor.

## Run in Wokwi
1. Create a new ESP32 project at https://wokwi.com/projects/new/esp32.
2. Replace `sketch.ino` with the supplied file.
3. Open `diagram.json` in the project and replace its contents with the supplied file.
4. In the Library Manager, add **DHT sensor library** by Adafruit. If prompted, also add **Adafruit Unified Sensor**.
5. Press Run and open the Serial Monitor. Set the baud rate to **115200**.
6. Confirm that temperature and humidity values appear about every 2 seconds.

## Before submitting
- Run the circuit yourself.
- Capture your own Wokwi circuit screenshot and Serial Monitor screenshot.
- Add your observations and any errors you fixed.
- Upload the completed `week1` folder to your public GitHub repository.

Do not claim that the project is complete until you have run it and verified the output. These are starter files; personalize and test them before submission.
