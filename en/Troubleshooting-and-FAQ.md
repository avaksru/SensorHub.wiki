# Troubleshooting & FAQ

> [[ru/Troubleshooting-and-FAQ|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

## USB flashing

**The tool sees no port / "Failed to connect"**
- 🔄 Try another USB cable (most troubles are charge-only cables)
- 🔄 Another USB port, no hubs
- ⌨️ Hold the **BOOT** button while pressing **Connect**, release after it starts
- Drivers: if the port never appears in the OS — install CP210x or CH340 drivers (depends on your board's chip)

**Programming aborts with errors**
- Drop the speed to `115200`
- Don't use the board meanwhile; close other port tools (Arduino IDE etc.)

**"I want to start over from scratch"**
- esptool-js has an **Erase** button (wipes the whole memory): press it, then flash again per our guide
- Settings live in a separate "pocket" — after an Erase and a fresh install everything is clean

## Wi-Fi and the panel

**The SensorHub-AP network does not appear**
- Wait up to 20–30 seconds after power-on (the device first tries the configured Wi-Fi)
- If Wi-Fi is configured and the network is reachable — the device is in your network; SensorHub-AP appears only on failures
- Check that you flashed the file for your board

**Will not join the home Wi-Fi**
- ⚠️ Make sure the network is **2.4 GHz** — ESP32 cannot see 5 GHz networks
- The password down to every character (no trailing spaces)
- Prefer a network name without special characters

**Opening `http://192.168.4.1` does nothing**
- You should be connected to `SensorHub-AP`, not to your own network
- In Chrome type the full `http://` address (not https)

**I don't know the IP after joining my Wi-Fi**
- The router's client list → look for **SensorHUB**
- Or briefly switch your Wi-Fi off: not finding its network, the device opens SensorHub-AP, and the panel shows the fresh IP once more

## Sensors

**The card is empty / dashes instead of values**
- Check the sensor's power and wires
- For I2C: press **🔎 scan** — if the sensor's address is not in the list, check the wiring (SDA↔SCL, power) or the address
- Check the address on the card (`0x76` for BME280, `0x23` for AHT20, `0x44` for SHT3x/SCD4x, `0x46` for SHT4x)
- The card's **↗ test** polls right now and shows any error

**DS18B20 always shows odd 85 °C**
- 85 °C is DS18B20's "default" number when it is unpowered or lacks the pull-up: check the 4.7 kΩ resistor between DATA and 3.3V and the DATA wire

**An NTC thermometer gives strange values**
- Check the wiring scheme (the "circuit" parameter on the card): 1 = NTC on the power side, 2 = NTC to ground; the ballast resistor value must match reality

## Scripts

**"Test" answers `ok: false`**
- Read the error text — it usually points to a line. Frequent causes: a missing `end`, typos, `==` where `=` was needed…

**A script element runs but the card stays empty**
- The script must return a table `{ key = number }` — not just call `log(...)`

**I can't see my script in the list**
- File name rules: lowercase latin letters, digits, `_`, exactly one `.` before `lua` at the end, up to 47 chars — e.g. `avg_temp.lua`

**An effect lit up and died**
- A frame error (`on_frame`) turns the effect off. Open the journal from "Test" or the console in System; fix and save — it restarts by itself

## MQTT

**The status dot says "no broker connection"**
- Check the address format: `mqtt://192.168.1.10:1883` (a port is required; use `ssl://` for TLS brokers)
- The broker should be on the same network as the device
- Look at the System tab: the "Lua" field and the MQTT status

**It publishes, but Home Assistant shows nothing**
- Make sure HA's MQTT integration points to the same broker (same host, port, login/password)
- Subscribe yourself: the broker's log shows what actually arrives

## Updates and storage

**After an OTA update the version did not change**
- Upload the `ota_*.bin` for your board (not `marged`, which is USB-only)

**An over-the-air update failed**
- Just flash `marged_*.bin` over USB and start over

**It rebooted and settings are gone**
- Settings are stored automatically; they can disappear only with a partition table change
- Always keep a backup (Export) from the System tab

## FAQ

**How many sensors can I plug in?**
I2C — one bus holds many (practically ~8–10 devices with distinct addresses); DS18B20 — dozens per wire. It's your wiring that matters more.

**How many LEDs in a strip?**
Up to 512 WS2812 — 8×8, 16×32 matrices and so on; one plain LED output.

**What if the power goes off?**
Nothing breaks. Settings and scripts are saved. Readings resume from power-up.

**Can I add a driver for an exotic sensor?**
A script can read any pin and turn its number into a value ([[en/Lua-Script-Examples|example #3]]). For out-of-list I2C sensors — [[en/For-Advanced|developers' page]].

➡ ⬅ [[en/MQTT|Back: MQTT]] · ➡ [[en/For-Advanced|Next: For the advanced]]