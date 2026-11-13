# SensorHub — a sensor data acquisition system

> [[ru/Home|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

**SensorHub** is an ESP32-based hardware and software system designed to collect readings from sensors (temperature, humidity, pressure, CO₂ concentration), display them in a web interface, control actuators, run user scripts and transfer data over MQTT to home-control systems.

No programming is required: all operations are performed in the web interface. When needed, users can create small scripts, edited directly in the browser.

## Features

- Display of sensor readings in the web interface with automatic refresh
- Adding and configuring interface elements without firmware changes
- Control of relays, lighting and LED strips via interface buttons
- User scripts: computing derived values, schedule- and reading-based automation, MQTT publishing
- Control of addressable WS2812 LED strips (up to 512 LEDs) with built-in and custom effects
- Integration with Home Assistant and other systems over MQTT
- Wi-Fi operation, over-the-air (OTA) updates, settings and scripts stored in the device

## Recommended reading order

1. [[en/Install-Firmware|Install the Firmware]] — a one-time write of the program to the board over USB
2. [[en/First-Start|First Start]] — joining the device to your Wi-Fi network
3. [[en/Web-Interface|Web Interface]] — an overview of the control panel
4. [[en/Sensors-Setup|Sensors and Elements]] — wiring sensors and actuators
5. [[en/Lua-Scripts|Lua Scripting Basics]] and [[en/Lua-Script-Examples|Script Examples]]
6. [[en/LED-Effects|Lights and Effects]] — controlling LED strips
7. [[en/MQTT|MQTT]] — integration with home systems
8. [[en/Troubleshooting-and-FAQ|Troubleshooting and FAQ]] — solutions to common problems

## Glossary

| Term | Meaning |
|---|---|
| Firmware | The device program; "installing firmware" means writing the program into the board memory |
| Web interface | The control page in a browser |
| Element | One card in the interface — readings or controls for a single sensor or device |
| Script | A small user program, stored in the device and edited in the browser |
| MQTT | A messaging protocol widely used in smart-home systems |
| OTA | Firmware update over the network, without a cable |

## Obtaining the firmware

Ready firmware files are published on the [releases page](https://github.com/avaksru/SensorHub/releases). The freshest build is under **Nightly** and is refreshed automatically. File selection and the installation procedure are described in the [[en/Install-Firmware|installation guide]].

## Technical information

Details on the internal design, building from sources and the REST API are given on the [[en/For-Advanced|Advanced Topics]] page.

---
**Back:** [[Home|Landing page]] · **Next:** [[en/Install-Firmware|Install the Firmware]]