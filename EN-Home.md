# SensorHub — a sensor data acquisition system

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Home) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Home)

**SensorHub** is an ESP32-based hardware and software system designed to collect readings from sensors (temperature, humidity, pressure, CO₂ concentration), display them in a web interface, control actuators, run user scripts and transfer data over MQTT to home-control systems.

No programming is required: all operations are performed in the web interface. When needed, users can create small scripts, edited directly in the browser.

## Features

- Display of sensor readings in the web interface with automatic refresh
- Adding and configuring interface elements without firmware changes
- Control of relays, lighting and LED strips via interface buttons
- User scripts: computing derived values, schedule- and reading-based automation, MQTT publishing
- Control of addressable WS2812 LED strips (up to 512 LEDs) with built-in and custom effects
- Integration with Home Assistant and other systems over MQTT
- Wi-Fi operation, over-the-air (OTA) updates or a no-OTA build for more application space, settings and scripts stored in the device

## Recommended reading order

1. [Install the Firmware](https://github.com/avaksru/SensorHub/wiki/EN-Install-Firmware) — a one-time write of the program to the board over USB
2. [First Start](https://github.com/avaksru/SensorHub/wiki/EN-First-Start) — joining the device to your Wi-Fi network
3. [Web Interface](https://github.com/avaksru/SensorHub/wiki/EN-Web-Interface) — an overview of the control panel
4. [Sensors and Elements](https://github.com/avaksru/SensorHub/wiki/EN-Sensors-Setup) — wiring sensors and actuators
5. [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts) and [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples)
6. [Graphs and Data Recorder](https://github.com/avaksru/SensorHub/wiki/EN-Graphs) — storing history and configuring chart points
7. [Automations](https://github.com/avaksru/SensorHub/wiki/EN-Automations) and [Templates](https://github.com/avaksru/SensorHub/wiki/EN-Templates) — automation rules and substitution syntax
8. [Virtual Thermostat](https://github.com/avaksru/SensorHub/wiki/EN-Thermostat) — hysteresis and weather-dependent thermostats controlled from automations and scripts
9. [LED: Quick Start](https://github.com/avaksru/SensorHub/wiki/EN-LED-Quick-Start) — step-by-step guide to turn on an LED, change colour and brightness, and start effects
10. [LED Lua Examples](https://github.com/avaksru/SensorHub/wiki/EN-LED-Script-Examples) — ready scripts for strips and matrices
11. [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects) — full reference for LED functions and effects
12. [MQTT](https://github.com/avaksru/SensorHub/wiki/EN-MQTT) — integration with home systems
13. [Firmware HTTP API](https://github.com/avaksru/SensorHub/wiki/EN-HTTP-API) — complete REST API reference
14. [Troubleshooting and FAQ](https://github.com/avaksru/SensorHub/wiki/EN-Troubleshooting-and-FAQ) — solutions to common problems

| Term | Meaning |
|---|---|
| Firmware | The device program; "installing firmware" means writing the program into the board memory |
| Web interface | The control page in a browser |
| Element | One card in the interface — readings or controls for a single sensor or device |
| Script | A small user program, stored in the device and edited in the browser |
| MQTT | A messaging protocol widely used in smart-home systems |
| OTA | Firmware update over the network, without a cable |

## Obtaining the firmware

Ready firmware files are published on the [releases page](https://github.com/avaksru/SensorHub/releases). The freshest build is under **Nightly** and is refreshed automatically. File selection and the installation procedure are described in the [installation guide](https://github.com/avaksru/SensorHub/wiki/EN-Install-Firmware).

## Technical information

Details on the internal design, building from sources and the REST API are given on the [Advanced Topics](https://github.com/avaksru/SensorHub/wiki/EN-For-Advanced) page.

---
**Back:** [Landing page](https://github.com/avaksru/SensorHub/wiki/Home) · **Next:** [Install the Firmware](https://github.com/avaksru/SensorHub/wiki/EN-Install-Firmware)
