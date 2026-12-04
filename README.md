# Smart Ambulance Detection & Traffic Signal Priority System

A low-cost, router-free prototype that gives an ambulance a green signal. The ambulance unit sends an emergency packet over **ESP-NOW**; the traffic signal unit forces the ambulance lane to **GREEN** and the cross lane to **RED**, confirms the ambulance has crossed using an **IR sensor**, then safely returns to the normal cycle. Live events are streamed to a Raspberry Pi / laptop dashboard.

Final-year ECE project, HKBK College of Engineering, Bengaluru (VTU).

## How it works

1. **Ambulance unit** (ESP8266) toggles emergency mode with a push button. While active, the buzzer and LED blink and an ESP-NOW packet is re-sent continuously.
2. **Signal unit** (ESP32) receives the packet and switches to priority: **Lane 1 (ambulance corridor) GREEN, Lane 2 (cross traffic) RED**.
3. An **IR obstacle sensor** at the roadside confirms the ambulance has passed. A **5 second clearance countdown** then restores normal operation.
4. **Fail-safe:** if no packet is received for 5 seconds (ambulance out of range or switched off), the signal returns to normal.
5. **Incident lockout:** after a run, repeated beacons from the same ambulance are ignored until its button is toggled off, so it cannot re-trigger the junction by accident.

Normal cycle: 5 s green/red per lane, 2 s yellow.

```
 [ESP8266 Ambulance] --ESP-NOW (2.4 GHz, no router)--> [ESP32 Signal Unit] --UART/USB--> [Raspberry Pi / Laptop]
   button, buzzer, LED                                   2 x R/Y/G LEDs, IR sensor,        Python logger, Tkinter GUI,
                                                         16x2 I2C LCD                      Flask web dashboard
```

## Hardware

| Unit | Components |
|------|-----------|
| Ambulance | ESP8266 NodeMCU, push button (D5), active buzzer (D2), red LED (D1) |
| Signal | ESP32 DevKit V1, 2 x traffic lights (R/Y/G LEDs), IR obstacle sensor (GPIO 14), 16x2 I2C LCD (auto-detects 0x27 / 0x3F) |
| Monitor | Raspberry Pi (UART) or any laptop (USB serial) |

Full wiring in [`docs/pin_configuration.csv`](docs/pin_configuration.csv), parts list in [`docs/component_list.csv`](docs/component_list.csv).

| Signal unit (ESP32) | GPIO |
|---|---|
| Lane 1 Red / Yellow / Green | 25 / 26 / 27 |
| Lane 2 Red / Yellow / Green | 32 / 33 / 18 (GPIO 35 is input-only, so not used) |
| LCD SDA / SCL | 21 / 22 |
| IR sensor OUT | 14 |
| UART to Pi (TX2 / RX2) | 17 / 16 |

## Repository structure

```
esp8266_ambulance/     Ambulance transmitter firmware
esp32_signal/          Traffic signal receiver + state machine firmware
raspberry_pi_monitor/  pi_monitor.py (console logger), dashboard_gui.py (Tkinter GUI)
web_dashboard/         Flask web dashboard (server.py, templates, static)
tests/                 Single-component test sketches (LEDs, LCD, IR, HC-SR04, MAC address)
docs/                  Pin configuration and component list
```

## Getting started

**Firmware (Arduino IDE)**
1. Install the ESP32 and ESP8266 board packages and the `LiquidCrystal_I2C` library.
2. Upload `tests/test_get_mac_address` to the ESP32 and note its MAC address from the Serial Monitor.
3. In `esp8266_ambulance/esp8266_ambulance.ino`, replace `broadcastAddress[]` with that MAC.
4. Upload `esp32_signal/` to the ESP32 and `esp8266_ambulance/` to the ESP8266.
5. Power both. Press the ambulance button: Lane 1 turns green, Lane 2 red. Pass an object in front of the IR sensor to see the clearance countdown.

**Monitoring (Python 3)**
```bash
pip install pyserial flask
python raspberry_pi_monitor/pi_monitor.py          # console logger
python raspberry_pi_monitor/dashboard_gui.py       # Tkinter GUI
cd web_dashboard && python server.py               # web dashboard at http://localhost:5000
```
The web dashboard falls back to a simulation mode when no hardware is connected.

## Demo

Demo video: _add link here_

## Known limitations

- Emergency trigger is a manual button; the prototype does not auto-detect the ambulance.
- ESP-NOW packets are not authenticated or encrypted in this version (any device that knows the receiver MAC could send a packet).
- Single junction prototype.
- Latency and range figures have not been formally measured yet.

## Future work

- Authenticated, encrypted ESP-NOW requests (registered ambulance ID, sequence numbers, HMAC)
- Amber / all-red safety transition before priority green
- Multi-junction relay (J1 → J2) for an automatic green corridor
- IR stop-line sensors at each approach
- Measured range, latency and packet-delivery tests
- Custom PCB (KiCad)

## Team

HKBK College of Engineering, Dept. of ECE, Bengaluru

- Noor Mohammed
- Mohammed Farhan Shariff
- Mohammed Younus
- Md Irfan Ulla Khan
- Marvel

Guide: Dr. Hashinur Islam · Co-guide: Dr. Aryalekshmi B N

## License

MIT, see [LICENSE](LICENSE).
