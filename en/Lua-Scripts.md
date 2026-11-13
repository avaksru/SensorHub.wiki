# Lua scripts from zero

> [[ru/Lua-Scripts|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

Scripts are tiny programs living inside the device. You write them right in the browser, in **Lua** — a very simple language, close to plain "if this, do that" instructions.

**Why you want them:**

- compute a new value from existing ones (average of two thermometers, unit conversion, smoothing jitter);
- automation: switch a relay by time, by readings, by a door contact;
- publish data over MQTT, write into panel toggles, light LEDs.

---

## The main words

| Word | Meaning |
|---|---|
| **Script file** | a `name.lua` file stored in the device |
| **`on_update()`** | the main function, called on schedule (the element's "poll period") |
| **`sensors`** | a table with the latest readings of every element: `sensors.bme1.temperature` |
| **`state`** | the script's memory: what you put here survives until the next call and beyond |
| **`return {…}`** | what the script returns becomes its readings in the panel: `{ value = 21.5 }` |

## How it works, plainly

Every 5 seconds (or whatever you configure) the device wakes your script, puts the latest readings of all sensors in front of it (`sensors`) and asks: "so, what do we compute?". The script hands back a number (or a small table of numbers) — it shows up as the element's reading and is available to all other scripts.

Scripts can act as well: drive pins (`gpio_write`), publish to MQTT (`mqtt_publish`), write virtual elements (`virtual_set`), light LEDs (`rgb_*`), read time (`time`, `date_str`).

## Your first script — "Hello"

**Step 1.** Open the **Scripts** tab.

**Step 2.** Press **＋ Lua file**, name it `hello.lua` (lowercase latin letters, digits and `_`, ends with `.lua`).

**Step 3.** Paste:

```lua
-- My first script
log("Hello from a script! Booted ", time_ms(), " ms ago")
```

**Step 4.** Press **Save**.

**Step 5.** Press **Test** — a result window appears: `ok: true` and a journal line "Hello from a script! …". 🎉

## Your first sensor script

Now a script that returns a number (and therefore appears in the panel):

**Step 1.** **＋ Lua file** → name `demo.lua` → paste:

```lua
-- A sensor script: returns an arbitrary 0..100 value
function on_update()
  return math.random() * 100
end
```

**Step 2.** **Save** → **Test**: the window shows `"result": {"value": 47.83}` — your number.

**Step 3.** Bind the script to an element so it runs on schedule:

- the **Sensors** tab → **＋ Add sensor**
- **Driver** → `lua`, **Type** → `SCRIPT`
- **ID** → `demo1`, **Script file** → `demo.lua`
- **Poll period** → `1000` (once a second)
- **✔ Save**

Now the `demo1` card shows a fresh number every second.

## Rules and limits (so nothing surprises you)

| Rule | Numbers |
|---|---|
| Minimum run period | 250 ms |
| How long a script may think | up to 250 ms — then a watchdog stops it |
| `sleep_ms()` slowdowns | max 1000 ms, and it slows down **other** scripts too |
| What an error does | nothing bad: an error label appears in the list, the system keeps running |
| File name rules | latin letters, digits, `_`, up to 47 chars + `.lua` |
| Script file size | up to 60 KB |
| Text readings | readings are numbers always; text — via `virtual_get(id)` |

💡 *Live help is on the device itself: the editor has a "Reference" section — the same facts as on this page, always at hand.*

## Where to find errors

- the **Test** button — shows the error text and the `log(...)` journal
- the script list — marks files with errors
- the **System** tab — the "Lua" status

Ready recipes: [[en/Lua-Script-Examples|Script examples]] — "average thermometers", "light by schedule" etc. About LED animations — [[en/LED-Effects|Lights & effects]].

➡ ⬅ [[en/Sensors-Setup|Back: Sensors & elements]] · ➡ [[en/Lua-Script-Examples|Next: Script examples]]