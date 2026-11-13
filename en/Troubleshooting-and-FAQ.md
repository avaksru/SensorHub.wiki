# Troubleshooting and FAQ

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/ru/Troubleshooting-and-FAQ) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/en/Troubleshooting-and-FAQ)

## USB flashing

**The tool does not detect the port / "Failed to connect".**
Check the cable (a frequent cause is a cable without data lines) and another USB port without hubs. If that fails, press **Connect** while holding the **BOOT** button on the board, releasing it once the procedure starts. If the port never appears in the OS, install the CP210x or CH340 driver depending on the board's chip.

**Flashing aborts with errors.**
Reduce the speed to `115200`, do not use the board during flashing, close other programs that open the port (Arduino IDE and similar).

**A full device reset is required.**
The esptool-js utility provides an **Erase** button (a complete memory wipe): perform the erase, then install the firmware per the guide. Settings are kept in a separate memory section and are removed together with it.

## Wi-Fi and the panel

**The SensorHub-AP network does not appear.**
Wait 20–30 seconds after power-on: the device first attempts the configured network. With a working Wi-Fi the backup access point is enabled only in case of failures. Make sure the firmware matches your board.

**The device does not join the home network.**
Make sure the network operates in the **2.4 GHz** band — the board cannot see 5 GHz networks. Enter the password exactly, without trailing spaces; where possible use a network name without special characters.

**`http://192.168.4.1` is unreachable.**
The client must be joined to the `SensorHub-AP` network, not the home one. Enter the full address with `http://`.

**The IP address after setup is unknown.**
Find the device in the router's client list by the name **SensorHUB**, or briefly switch your Wi-Fi off — the device opens the backup access point and the panel shows the address.

## Sensors

**The card is empty.**
Check the sensor's power and wiring. For I2C press **🔎 scan**: if the address is not detected, check the SDA/SCL connections and power. Verify the address in the card (standard values: `0x76` — BME280, `0x23` — AHT20, `0x44` — SHT3x/SCD4x, `0x46` — SHT4x). Use **↗ test** for a one-time check.

**DS18B20 always shows 85 °C.**
85 °C is the sensor's default value when it is unpowered or has no pull-up: check the 4.7 kΩ resistor between DATA and 3.3V and the DATA line.

**An NTC thermistor gives incorrect values.**
Check the wiring scheme (the "Circuit" parameter: 1 — NTC to power, 2 — NTC to ground) and that the ballast resistor value matches the physical resistor.

## Scripts

**The "Test" button shows `ok: false`.**
Study the error text: it usually contains the line number. Typical causes: an unclosed `end`, typos, `==` where `=` was intended, comparing a number with a string.

**A script element runs but the card is empty.**
The script must return a table `{ key = number }` — a mere `log(...)` call produces no readings.

**The file is not shown in the list.**
Check the file name: lowercase latin letters, digits, `_`, a single `.lua` extension, up to 47 characters, e.g. `avg_temp.lua`.

**An effect terminates on its own.**
An error in a frame (`on_frame`) disables the effect. Study the journal via "Test" or the details on the "System" tab; after the file is fixed and saved the effect resumes automatically.

## MQTT

**The indicator shows no broker connection.**
Check the address format: `mqtt://192.168.1.10:1883` (a port is required; use `ssl://` for TLS). The broker must be reachable in the same network. Diagnostics — the "System" tab: the Lua and MQTT fields.

**Publishing works, but Home Assistant shows nothing.**
Make sure HA's MQTT integration points to the same broker (address, port, credentials). Check the broker's log for arriving messages.

## Updates and storage

**The version did not change after an OTA update.**
Use the `ota_*.bin` file matching your board; `marged_*.bin` files are for USB flashing only.

**An OTA update was interrupted.**
Flash `marged_*.bin` over USB and repeat the update.

**Settings disappeared after a reboot.**
Settings are saved automatically; a loss is possible only with a partition-table change. It is recommended to maintain a backup (Export) from the "System" tab.

## FAQ

**How many sensors can be connected?**
The I2C bus allows many devices (practically up to 8–10 with distinct addresses); DS18B20 — dozens on one line. The limits are defined by wiring quality and power.

**How many LEDs are supported?**
Up to 512 WS2812 (8×8, 16×32 matrices and similar); one plain-LED output.

**What happens on a power cut?**
Settings and scripts are preserved; readings start accumulating from power-up.

**Can a sensor that is not in the list be connected?**
A script can read any pin and convert its values ([example No. 3](https://github.com/avaksru/SensorHub/wiki/en/Lua-Script-Examples)). For I2C sensors outside the list a custom component is required — see [Advanced Topics](https://github.com/avaksru/SensorHub/wiki/en/For-Advanced).

---
**Back:** [MQTT](https://github.com/avaksru/SensorHub/wiki/en/MQTT) · **Next:** [Advanced Topics](https://github.com/avaksru/SensorHub/wiki/en/For-Advanced)