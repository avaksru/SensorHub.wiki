# SensorHub — a little "smart" box for sensors

> [[ru/Home|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

**SensorHub** is a small ESP32-based device that gathers readings from sensors (temperature, humidity, pressure, CO₂…), shows them in a simple browser panel, can switch relays and lamps on and off, run your scripts, and send data to smart-home systems over MQTT.

No programming required — everything is done with clicks in the web panel. And when you want more, little scripts live inside the device and can be written right in the browser (details on the [[en/Lua-Scripts|Lua Scripts]] page).

## What it can do

- 🌡 Show sensor readings in a neat auto-updating panel
- 🎛 Add and configure sensors with a few clicks
- 💡 Control relays, lamps and LED strips with panel buttons
- 📝 Run your scripts: average two thermometers, switch light by schedule, publish data over MQTT…
- 🌈 Light WS2812 LED strips (up to 512 LEDs) with built-in and custom effects
- 📡 Feed Home Assistant and other systems via MQTT
- 🌐 Work over Wi-Fi, update itself over the air (OTA), keep settings and scripts inside

## Where to start

1. [[en/Install-Firmware|Install the firmware]] — put the program into the board in 10 minutes
2. [[en/First-Start|First start]] — join your Wi-Fi and open the panel
3. [[en/Web-Interface|Web interface]] — a tour of the panel
4. [[en/Sensors-Setup|Sensors & elements]] — add sensors, relays, switches
5. [[en/Lua-Scripts|Lua scripts from zero]] and [[en/Lua-Script-Examples|Script examples]]
6. [[en/LED-Effects|Lights & effects]] — WS2812 strips: fire, aurora, plasma and your own animations
7. [[en/MQTT|MQTT]] — connect Home Assistant and friends
8. [[en/Troubleshooting-and-FAQ|Troubleshooting & FAQ]] — when something goes differently

## A tiny glossary

| Word | Plain meaning |
|---|---|
| **Firmware** | The device program. "Installing firmware" = "writing the program into the board" |
| **Panel / web interface** | The browser page you control everything from |
| **Element** | One card in the panel: "living-room temperature", "bedroom lamp"… |
| **Script** | A small recipe-like program, written in the browser, stored in the device |
| **MQTT** | A radio-mail for smart homes: the device drops letters into inboxes, Home Assistant reads them |
| **OTA** | Firmware updates "over the air", with no cable |

## Where to get the firmware

Ready firmware lives on GitHub: the [releases page](https://github.com/avaksru/SensorHub/releases). The freshest build is the "Nightly release" (**nightly**, refreshed automatically). Which file to take and how to flash — at the start of the [[en/Install-Firmware|installation guide]].

## Technical bits

Curious what's inside, how to build firmware yourself, or what REST API the device has — see [[en/For-Advanced|the advanced page]].

---
🏠 → ➡ [[en/Install-Firmware|Next: Install the firmware]]