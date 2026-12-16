# Lua Scripting Basics

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Scripts) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts)

Scripts are small user programs stored in the device and edited in the browser. The language is **Lua**.

## Purpose of scripts

- Computing derived values from sensor readings: averages, unit conversions, filtering;
- Automation: driving relays by schedule, by readings and by signals;
- Publishing data over MQTT, making HTTP requests to external services, writing virtual-element values, controlling lighting.

## Key concepts

| Concept | Purpose |
|---|---|
| Script file | a `name.lua` file stored in the device |
| `on_update()` | the script's main function; called on the element's schedule |
| `sensors` | a table of the latest readings of all elements: `sensors.bme1.temperature` |
| `state` | the script's storage table; values persist between calls |
| return value | a table `{ attribute = number }`; displayed in the panel as the element's reading |

## Operating principle

At the configured interval (the element's poll period) the device calls `on_update()`, passing the latest readings of all sensors in the `sensors` table. The returned number (or table of numbers) appears as the element's reading on the "Sensors" tab and is available to other scripts.

Besides computing, a script can perform actions: drive pins (`gpio_write`), publish MQTT messages (`mqtt_publish`), subscribe to MQTT (`mqtt_subscribe`), make HTTP requests (`http_get`, `http_post` with options `timeout_ms`, `max_size`, `headers`, etc.), write virtual elements (`virtual_set`), control virtual thermostats (`thermostat_set`, `weather_thermostat_set`, `pid_set`), control lighting (`rgb_*`), read time (`time`, `date_str`).

## Your first script

**Step 1.** Open the **Scripts** tab.

**Step 2.** Press **＋ Lua file** and name it `hello.lua` (lowercase latin letters, digits, `_`; the `.lua` extension).

**Step 3.** Paste:

```lua
-- The first script
log("The script is running; ", time_ms(), " ms since start")
```

**Step 4.** Press **Save**.

**Step 5.** Press **Test**. The result window shows `ok: true` and a journal line with the script's message.

## Your first sensor script

**Step 1.** **＋ Lua file** → the name `demo.lua` → paste:

```lua
-- A sensor script: returns a 0..100 value
function on_update()
  return math.random() * 100
end
```

**Step 2.** **Save** → **Test**: the window shows a result such as `"value": 47.83`.

**Step 3.** Bind the script to an element so it runs on schedule:

- the **Sensors** tab → **＋ Add sensor**
- **Driver** — `lua`, **Type** — `SCRIPT`
- **ID** — `demo1`, **Script file** — `demo.lua`
- **Poll period** — `1000` ms
- **✔ Save**

The `demo1` card will display a refreshing value every second.

## Limitations and rules

| Parameter | Value |
|---|---|
| Minimum run period | 250 ms |
| Maximum duration of one call | 250 ms (then the watchdog stops it) |
| `sleep_ms()` pause | up to 1000 ms; it also slows other scripts |
| Error handling | an error is recorded in the script list; the system keeps running |
| File name | latin letters, digits, `_`, up to 47 characters + `.lua` |
| File size | up to 60 KB |
| Reading value types | numbers only; text is available via `virtual_get(id)` |

**Note.** A brief function reference is available in the device interface: the "Scripts" tab → "Reference".

## Diagnostics

- The **Test** button shows the error text and the `log(...)` journal;
- Files with errors are marked in the script list;
- The **System** tab reflects the Lua state.

Ready solutions: [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples). Lighting control: [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects).

---
**Back:** [Sensors and Elements](https://github.com/avaksru/SensorHub/wiki/EN-Sensors-Setup) · **Next:** [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples)