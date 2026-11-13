# Web interface

> [[ru/Web-Interface|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

The control panel is one page with four tabs: **Sensors · Scripts · Connection · System**.

---

## The "Sensors" tab

All your **elements** live here — cards with readings and buttons.

What a card offers:
- readings (temperature, humidity, …) — refreshing automatically;
- manual **ON/OFF** buttons — for output elements (relay, lamp);
- **↗ test** — poll this sensor once, right now;
- element settings (clicking a card opens its form);
- **⇑** — the display order of attributes.

A card can be **hidden** — the element leaves the list but keeps working for scripts and MQTT.

### Example: adding your first sensor (BME280)

1. Wire the sensor (if you haven't yet):
   - sensor `VIN/3.3V` → board `3.3V`
   - `GND` → `GND`
   - `SDA` → board pin `21`
   - `SCL` → board pin `22`
2. **Sensors** tab → **＋ Add sensor**
3. Fill in:
   - **Driver** → `I2C sensor (esp_iot)`
   - **Type** → `BME280`
   - **ID** → `bme1` (made-up: latin letters and digits, no spaces)
   - **Poll period** → `5000` ms (read every 5 seconds; the value in ms is a period)
   - The rest (address `0x76`, bus `I2C_0`, pins 21/22) — normally left as is
4. **✔ Save**
5. In a few seconds the card shows temperature, humidity and pressure

💡 *Do not know your I2C sensor address? The Sensors tab has a **🔎 scan** button — it lists addresses found on the bus.*

## The "Scripts" tab

An editor for small programs right in the browser:

- on the left the list of script files; **＋ Lua file** creates a new one
- a big text editor with buttons: **Save**, **Test** (run once and see the result + log), **▶ Enable** (for light animations), **Delete**
- templates **🔥 fire / 🌌 aurora / ✨ plasma** — ready-made strip effects
- at the bottom **Reference** — a short description of every function available in scripts ("Script API" / "fx primitives" sub-tabs)

Get acquainted: [[en/Lua-Scripts|Lua scripts from zero]] — and a gallery of recipes: [[en/Lua-Script-Examples|Script examples]].

## The "Connection" tab

- **Wi-Fi** — the network name, the password and the backup AP switch (see [[en/First-Start]])
- **MQTT** — broker address, login/password, topic prefix, switch (see [[en/MQTT|MQTT]])
- **Time** — NTP server and the time zone

## The "System" tab

- **Monitoring**: CPU load, free RAM, storage usage, uptime, task list, Lua status
- **Firmware update (OTA)** — update from the panel with an `ota_*.bin` file
- **Current firmware** — version and details
- **Backup** — **Export** downloads a file with all settings and scripts; **Import** restores them on the device
  ⚠️ *Wi-Fi and MQTT passwords are not stored in the backup — you re-enter them when moving to a new device.*
- **Reboot**

💡 *Tip: after configuring, press Export — it is a "photo" of your settings and scripts, safe for after any firmware update.*

➡ ⬅ [[en/First-Start|Back: First start]] · ➡ [[en/Sensors-Setup|Next: Sensors & elements]]