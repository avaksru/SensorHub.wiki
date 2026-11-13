# Script examples

> [[ru/Lua-Script-Examples|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

Ready recipes: paste the text into a new file in the "Scripts" tab, press **Save** → **Test**. Examples mention element ids (`bme1`, `temp_living`…), GPIO numbers (`4`, `6`…) and toggle names (`night`) — replace them with yours. The basics live on [[en/Lua-Scripts|Lua scripts from zero]].

---

## 1. Average temperature of two rooms

**Goal:** one element showing the average of the living room and the kitchen.

```lua
function on_update()
  local a = sensors.temp_living and sensors.temp_living.temperature
  local b = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not a and not b then return nil end      -- no readings at all
  if not a then return b end                  -- only one thermometer is up
  if not b then return a end
  return (a + b) / 2
end
```

Bind it: **Sensors → ＋ Add** → Driver `lua` / Type `SCRIPT` → File: the script's name → ID `avg_temp`.

## 2. Smoothing a jittery sensor

**Goal:** the sensor jumps ±1°, you want a calm curve.

```lua
-- Slowly drifts toward the real value
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.smooth = state.smooth == nil and t or state.smooth * 0.9 + t * 0.1
  return math.floor(state.smooth * 10 + 0.5) / 10   -- round to 0.1
end
```

💡 *`state` is the script's memory — whatever you put there survives to the next run.*

## 3. Convert an ADC pin to "light percent"

**Goal:** a photoresistor module is wired to GPIO 4; show 0–100 %.

```lua
function on_update()
  local raw = adc_read(4)          -- raw ADC 0..4095
  if not raw then return nil end
  return math.floor(raw / 4095 * 100)
end
```

## 4. Thermostat with hysteresis

**Goal:** switch a heater (relay on GPIO 6) on below 18 °C and off above 20 °C.

```lua
local PIN = 6
local LOW, HIGH = 18, 20

function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  if not state.ready then
    gpio_mode(PIN, 'out')
    state.ready, state.on = true, false
  end
  if not state.on and t < LOW  then state.on = true end
  if state.on and t > HIGH then state.on = false end
  gpio_write(PIN, state.on and 1 or 0)
  return { heater = state.on and 1 or 0 }
end
```

💡 *Two thresholds instead of one (hysteresis) — so the relay does not chatter right at the boundary.*

## 5. Light by schedule

**Goal:** a lamp on GPIO 5 shines 18:00–23:00.

```lua
local PIN = 5

function on_update()
  local d = os.date('*t')                 -- time table: d.hour, d.min, d.wday
  if not d then return nil end            -- time not synced yet
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  local lamp_on = d.hour >= 18 and d.hour < 23
  gpio_write(PIN, lamp_on and 1 or 0)
  return { lamp = lamp_on and 1 or 0 }
end
```

💡 *The time zone is set in the "Connection" tab. Weekdays: `d.wday`, 1 = Sunday, weekdays = `d.wday >= 2 and d.wday <= 6`.*

## 6. A master switch from the panel

**Goal:** the panel has a virtual toggle `night`; it controls the lamp on GPIO 8.

```lua
local PIN = 8

function on_update()
  local sw = virtual_get('night')         -- SWITCH: 1 or 0
  if not sw then return nil end
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  gpio_write(PIN, (sw == 1) and 1 or 0)
  return { value = sw }
end
```

Creating a SWITCH: **Sensors → ＋ Add** → Driver `virtual` / Type `SWITCH` → ID `night`, tick **Keep state**.

## 7. A pin button toggles a relay

**Goal:** a button (GPIO 7, between the pin and GND) flips a relay (GPIO 6).

```lua
local BUTTON, RELAY = 7, 6

function on_update()
  if not state.ready then
    gpio_mode(BUTTON, 'in_pu')            -- pull-up: released = 1
    gpio_mode(RELAY, 'out')
    gpio_write(RELAY, 0)
    state.ready = true
  end
  local pressed = gpio_read(BUTTON) == 0  -- pressed = 0
  if pressed and not state.was then
    state.on = not state.on               -- toggle on a press edge
  end
  state.was = pressed
  gpio_write(RELAY, state.on and 1 or 0)
  return { value = state.on and 1 or 0 }
end
```

💡 *Set the poll period of such an element to 200–300 ms to catch presses.*

## 8. Publish all readings to MQTT

**Goal:** once per period, publish all telemetry as one JSON message.

```lua
function on_update()
  if not mqtt_connected() then return nil end
  mqtt_publish('/sensorhub/all', json_encode(sensors))
  return nil
end
```

Broker setup and the plain explanation — [[en/MQTT|MQTT]].

## 9. Publish a value with a timestamp

**Goal:** to the topic `/sensorhub/kitchen/temp` publish `21.4 °C at 12:34`.

```lua
function on_update()
  if not mqtt_connected() then return nil end
  local t = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not t then return nil end
  local s = string.format('%.1f °C at %s', t, date_str('%H:%M') or '')
  mqtt_publish('/sensorhub/kitchen/temp', s)
  return nil
end
```

## 10. "Working hours" flag

**Goal:** output `1` on weekdays 09:00–18:00, otherwise `0`.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end
  local workday = d.wday >= 2 and d.wday <= 6     -- 1 = Sunday
  local in_hours = d.hour >= 9 and d.hour < 18
  return { work = (workday and in_hours) and 1 or 0 }
end
```

## 11. Device uptime

```lua
function on_update()
  return math.floor(time_ms() / 60000)   -- ms → minutes
end
```

## 12. Daily temperature maximum

**Goal:** show in the virtual element `max_today` how warm the day got.

```lua
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.max = state.max == nil and t or math.max(state.max, t)
  virtual_set('max_today', math.floor(state.max * 10) / 10)
  return nil
end
```

💡 *For the maximum to survive a reboot, enable **Keep state** on the `INPUT` element.*

## 13. Parsing JSON text

**Goal:** the virtual element `json_in` holds a JSON string; pull out its `value`.

```lua
function on_update()
  local t = virtual_get('json_in')       -- INPUT with a JSON string
  if not t then return nil end
  local data = json_decode(t)            -- text → table
  if type(data) == 'table' and data.value then
    return { value = tonumber(data.value) }
  end
  return nil
end
```

## Command cheat sheet

| Command | What it does |
|---|---|
| `log(...)`, `print(...)` | journal (visible in **Test**) |
| `sensors[id].attr` / `read(id)` | latest readings of any element |
| `virtual_get(id)` / `virtual_set(id, v)` | read / write virtual elements |
| `mqtt_publish(topic, s)` / `mqtt_connected()` | publish / connection status |
| `gpio_mode(p, 'in'\|'in_pu'\|'in_pd'\|'out')` | configure a pin |
| `gpio_read(p)` / `gpio_write(p, 0\|1)` | read / write a pin |
| `adc_read(p)` | raw ADC, 0..4095 |
| `time()`, `time_ms()` | unix seconds / ms since boot |
| `date_str(fmt)`, `os.date()` | local time (e.g. `'%H:%M'`) |
| `sync_time()` | restart time sync |
| `json_encode(t)`, `json_decode(s)` | table ↔ JSON text |
| `state`, `tick`, `self.id`, `self.script` | memory / run counter / this ID and file |

➡ ⬅ [[en/Lua-Scripts|Back: Lua scripts from zero]] · ➡ [[en/LED-Effects|Next: Lights & effects]]