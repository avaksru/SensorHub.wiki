# Web Interface

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Web-Interface) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Web-Interface)

The control panel consists of six tabs: **Sensors · Graphs · Automations · Scripts · Connection · System**.

## The "Sensors" tab

All **elements** are placed here — cards with readings and controls.

Card elements:

- sensor readings with automatic refresh;
- **ON/OFF** buttons — for output elements (relays, lighting);
- **↗ test** — a single poll of the sensor;
- the element's settings form (opened by clicking the card);
- the **⇑** button — the display order of readings;
- the **?** button — a tooltip with the driver, type, wiring, poll period, units and a Lua read example;
- the attribute letter button (e.g. **T**) — set MQTT/API precision (0–6 digits).

A card can no longer be hidden from the list — to temporarily stop publishing, adjust MQTT/API settings or disable the element itself.

### Example: adding a BME280 sensor

1. Wire the sensor to the board:
   - sensor `VIN/3.3V` to board `3.3V`
   - `GND` to `GND`
   - `SDA` to board pin `21`
   - `SCL` to board pin `22`
2. Open the **Sensors** tab → **＋ Add sensor**
3. Fill in the form:
   - **Driver** — `I2C sensor (esp_iot)`
   - **Type** — `BME280`
   - **ID** — `bme1` (latin letters and digits, no spaces)
   - **Poll period** — `5000` ms
   - The remaining fields (address `0x76`, bus `I2C_0`, pins 21/22) — default values
4. Press **✔ Save**
5. Within several seconds the card will display temperature, humidity and pressure

**Note.** The sensor's I2C bus address is determined with the **🔎 scan** button, which lists addresses detected on the bus.

## The "Scripts" tab

The script editor running in the browser:

- on the left — the list of script files; **＋ Lua file** creates a new one;
- a text editor with the buttons **Save**, **Test** (a single run with result and journal output), **▶ Enable** (for animations), **Delete**;
- templates **🔥 fire / 🌌 aurora / ✨ plasma** — ready strip effects;
- the **Reference** section — a description of the available functions ("Script API" / "fx primitives").

Details: [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts); collected recipes: [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples).

## The "Connection" tab

- **Wi-Fi** — the network name and password, the backup access-point mode;
- **MQTT** — the broker address, credentials, topic prefix ([MQTT](https://github.com/avaksru/SensorHub/wiki/EN-MQTT));
- **Time** — the NTP server, the time zone.

## The "System" tab

- **Monitoring**: CPU load, RAM, storage usage, uptime, the task list, the Lua state;
- **Firmware update (OTA)** — an update with an `ota_*.bin` file;
- **Current firmware** — version and build details;
- **Backup** — **Export** saves the settings and all scripts to a file; **Import** restores them on the device;
- **Reboot**.

**Important.** Wi-Fi and MQTT passwords are not included in the backup — they must be entered again when moving to another device.

**Recommendation.** After completing the setup perform an export — the file allows restoring the configuration after any re-flashing.

---
**Back:** [First Start](https://github.com/avaksru/SensorHub/wiki/EN-First-Start) · **Next:** [Sensors and Elements](https://github.com/avaksru/SensorHub/wiki/EN-Sensors-Setup)