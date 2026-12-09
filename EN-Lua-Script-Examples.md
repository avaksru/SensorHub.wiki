# Script Examples

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Script-Examples) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples)

Ready recipes: paste the text into a new file in the "Scripts" tab, press **Save** → **Test**. The examples use element ids (`bme1`, `temp_living`), GPIO numbers (`4`, `6`) and toggle names (`night`) — replace them with your values. The basics are given in [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts).

---

## 1. Average temperature of two rooms

**Goal.** One element displaying the average temperature of the living room and the kitchen.

```lua
function on_update()
  local a = sensors.temp_living and sensors.temp_living.temperature
  local b = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not a and not b then return nil end      -- no readings available
  if not a then return b end                  -- only one thermometer is up
  if not b then return a end
  return (a + b) / 2
end
```

Binding: **Sensors → ＋ Add** → Driver `lua` / Type `SCRIPT` → File: the script name → ID `avg_temp`.

## 2. Smoothing readings

**Goal.** The sensor gives unstable values; a smoother curve is required.

```lua
-- Drifts gradually toward the actual value
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.smooth = state.smooth == nil and t or state.smooth * 0.9 + t * 0.1
  return math.floor(state.smooth * 10 + 0.5) / 10   -- rounded to 0.1
end
```

**Note.** The `state` table preserves values between calls — the script's storage.

## 3. Converting an ADC pin value to percent

**Goal.** A photoresistor module is wired to GPIO 4; a 0–100 % reading is required.

```lua
function on_update()
  local raw = adc_read(4)          -- raw ADC 0..4095
  if not raw then return nil end
  return math.floor(raw / 4095 * 100)
end
```

## 4. Thermostat with hysteresis

**Goal.** Turn a heater on (relay on GPIO 6) below 18 °C and off at 20 °C.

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

**Note.** Two thresholds instead of one prevent rapid relay cycling near the trip point.

## 5. Lighting by schedule

**Goal.** A lamp on GPIO 5 is switched on daily between 18:00 and 23:00.

```lua
local PIN = 5

function on_update()
  local d = os.date('*t')                 -- the time table: d.hour, d.min, d.wday
  if not d then return nil end            -- time is not synced yet
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  local lamp_on = d.hour >= 18 and d.hour < 23
  gpio_write(PIN, lamp_on and 1 or 0)
  return { lamp = lamp_on and 1 or 0 }
end
```

**Note.** The time zone is configured on the "Connection" tab. Weekdays: `d.wday`, value 1 is Sunday; weekdays are `d.wday >= 2 and d.wday <= 6`.

## 6. A panel-driven master switch

**Goal.** A virtual toggle `night` in the panel controls a lamp on GPIO 8.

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

Creating a SWITCH: **Sensors → ＋ Add** → Driver `virtual` / Type `SWITCH` → ID `night`; enable **Keep state**.

## 7. A button driving a relay

**Goal.** A button press (GPIO 7, between the pin and GND) changes the relay state (GPIO 6).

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
    state.on = not state.on               -- toggling on press
  end
  state.was = pressed
  gpio_write(RELAY, state.on and 1 or 0)
  return { value = state.on and 1 or 0 }
end
```

**Recommendation.** Set the poll period of such an element to 200–300 ms so presses are registered promptly.

## 8. Publishing over MQTT with controlled rounding

**Goal.** Publish readings as JSON with a fixed number of digits.

**Important.** Readings are float32 numbers — `json_encode` prints them with a tail such as `21.40000095`. Rounding works only via `string.format`: the `%.2f` specification prints exactly two digits, so the tail never reaches the message.

```lua
-- Round to 2 digits: values without the float32 tail
local function f2(v)
  return v and string.format('%.2f', v) or 'null'
end

function on_update()
  local ms = time_ms()
  local d = read('scd1') or {}           -- readings of an SCD41 element
  if mqtt_connected() then
    -- The JSON is assembled manually: %.2f prints exactly 2 digits, no float32 tail
    local payload = string.format(
      '{"temperature":%s,"humidity":%s,"co2":%d,"uptime_s":%d%s}',
      f2(d.temperature),
      f2(d.humidity),
      d.co2 or 0,
      math.floor(ms / 1000),
      date_str() and string.format(',"stamp":"%s"', date_str()) or ''
    )
    mqtt_publish('sensorhub/' .. self.id, payload)
  else
    log('MQTT is not connected — publishing skipped')
  end
  return nil
end
```

**Note.** If digit control is not required, the simple variant is acceptable — `mqtt_publish('sensorhub/all', json_encode(sensors))`. Topics and the prefix are described on the [MQTT](https://github.com/avaksru/SensorHub/wiki/EN-MQTT) page.

## 9. Publishing a value with a timestamp

**Goal.** Publish `21.4 °C at 12:34` to the topic `/sensorhub/kitchen/temp`.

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

## 10. A "working hours" flag

**Goal.** Return `1` on weekdays between 09:00 and 18:00, otherwise `0`.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end
  local workday = d.wday >= 2 and d.wday <= 6     -- 1 = Sunday
  local in_hours = d.hour >= 9 and d.hour < 18
  return { work = (workday and in_hours) and 1 or 0 }
end
```

## 11. Device uptime ("1d HH:MM" format)

**Goal.** Display the device uptime as days and hours ("1d 05:23"). Script-element readings are always numbers, so the text string is written to a virtual `INPUT` element, while a numeric value is returned to the card.

```lua
-- A virtual INPUT element with ID uptime_text holds a "1d 05:23" string
function on_update()
  local total_min = math.floor(time_ms() / 60000)
  local days = math.floor(total_min / 1440)
  local h = math.floor((total_min % 1440) / 60)
  local m = total_min % 60
  virtual_set('uptime_text', string.format('%dd %02d:%02d', days, h, m))
  return { minutes = total_min }
end
```

**Binding.** Create two elements: the script card (Driver `lua` / `SCRIPT`, File: the script name, ID `uptime`) and a virtual `INPUT` element with ID `uptime_text` — the "1d 05:23" string will appear on its card.

## 12. Daily temperature maximum

**Goal.** Display the maximum temperature reached in a virtual element `max_today`.

```lua
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.max = state.max == nil and t or math.max(state.max, t)
  virtual_set('max_today', math.floor(state.max * 10) / 10)
  return nil
end
```

**Note.** For the value to survive a reboot, enable **Keep state** on the `INPUT` element.

## 13. Parsing a JSON string

**Goal.** A virtual element `json_in` holds a JSON string; extract its `value` field.

```lua
function on_update()
  local t = virtual_get('json_in')       -- INPUT with a JSON string
  if not t then return nil end
  local data = json_decode(t)            -- string → table
  if type(data) == 'table' and data.value then
    return { value = tonumber(data.value) }
  end
  return nil
end
```

## 14. Controlling a virtual thermostat

**Goal.** Start thermostat `floor_thermo` with target 22 °C and hysteresis 0.5 °C, and lower the target to 18 °C at night.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end

  if d.hour >= 23 or d.hour < 6 then
    thermostat_set("floor_thermo", true, 18.0, 0.5)
  else
    thermostat_set("floor_thermo", true, 22.0, 0.5)
  end

  return nil
end
```

**Note.** `thermostat_set(id, running, target, hysteresis)` controls a virtual thermostat. Parameters `running`, `target`, `hysteresis` are optional; `nil` leaves the previous value. Full setup instructions are on the [Virtual Thermostat](https://github.com/avaksru/SensorHub/wiki/EN-Thermostat) page.

## 16. Current value, min, max and hourly averages for the last 24 hours

**Goal.** For the `temp_living` temperature sensor return:

- current value;
- minimum and maximum over the last 24 hours;
- average value for each hour of the last 24 hours.

If the device has been running for less than 24 hours, min/max and hourly averages are computed over the available period.

```lua
local SENSOR_ID = "temp_living"
local ATTR = "temperature"
local HOURS = 24
local SAMPLES_PER_HOUR = 60 -- roughly one value per minute; adjust to your poll period
local MAX_SAMPLES = HOURS * SAMPLES_PER_HOUR

function on_update()
  local v = sensors[SENSOR_ID] and sensors[SENSOR_ID][ATTR]
  if type(v) ~= "number" then return nil end

  -- state.history is a ring buffer of { t_ms, value }
  state.history = state.history or {}
  local now = time_ms()
  local history = state.history

  -- drop samples older than 24 hours
  local cutoff = now - HOURS * 3600 * 1000
  local first = 1
  while first <= #history and history[first][1] < cutoff do
    first = first + 1
  end
  if first > 1 then
    for i = first, #history do
      history[i - first + 1] = history[i]
    end
    for i = #history - first + 2, #history do
      history[i] = nil
    end
  end

  -- add the current value
  table.insert(history, { now, v })
  -- hard size cap just in case
  while #history > MAX_SAMPLES do
    table.remove(history, 1)
  end

  -- min / max over the available period
  local minV, maxV = v, v
  for i = 1, #history do
    local val = history[i][2]
    if val < minV then minV = val end
    if val > maxV then maxV = val end
  end

  -- hourly averages for the last 24 hours (or less if data is scarce)
  local hourly = {}
  local hour_now = math.floor(now / (3600 * 1000))
  for offset = 0, HOURS - 1 do
    local hour = hour_now - offset
    local sum, count = 0, 0
    for i = 1, #history do
      local h = math.floor(history[i][1] / (3600 * 1000))
      if h == hour then
        sum = sum + history[i][2]
        count = count + 1
      end
    end
    if count > 0 then
      hourly[HOURS - offset] = sum / count
    else
      hourly[HOURS - offset] = nil
    end
  end

  -- round for display
  local function f1(x) return math.floor(x * 10 + 0.5) / 10 end

  return {
    current = f1(v),
    min_24h = f1(minV),
    max_24h = f1(maxV),
    avg_h_1 = hourly[1] and f1(hourly[1]) or nil,
    avg_h_2 = hourly[2] and f1(hourly[2]) or nil,
    avg_h_3 = hourly[3] and f1(hourly[3]) or nil,
    avg_h_4 = hourly[4] and f1(hourly[4]) or nil,
    avg_h_5 = hourly[5] and f1(hourly[5]) or nil,
    avg_h_6 = hourly[6] and f1(hourly[6]) or nil,
    avg_h_7 = hourly[7] and f1(hourly[7]) or nil,
    avg_h_8 = hourly[8] and f1(hourly[8]) or nil,
    avg_h_9 = hourly[9] and f1(hourly[9]) or nil,
    avg_h_10 = hourly[10] and f1(hourly[10]) or nil,
    avg_h_11 = hourly[11] and f1(hourly[11]) or nil,
    avg_h_12 = hourly[12] and f1(hourly[12]) or nil,
    avg_h_13 = hourly[13] and f1(hourly[13]) or nil,
    avg_h_14 = hourly[14] and f1(hourly[14]) or nil,
    avg_h_15 = hourly[15] and f1(hourly[15]) or nil,
    avg_h_16 = hourly[16] and f1(hourly[16]) or nil,
    avg_h_17 = hourly[17] and f1(hourly[17]) or nil,
    avg_h_18 = hourly[18] and f1(hourly[18]) or nil,
    avg_h_19 = hourly[19] and f1(hourly[19]) or nil,
    avg_h_20 = hourly[20] and f1(hourly[20]) or nil,
    avg_h_21 = hourly[21] and f1(hourly[21]) or nil,
    avg_h_22 = hourly[22] and f1(hourly[22]) or nil,
    avg_h_23 = hourly[23] and f1(hourly[23]) or nil,
    avg_h_24 = hourly[24] and f1(hourly[24]) or nil
  }
end
```

**How it works.**

- `state.history` keeps `{time_ms(), value}` pairs — a 24-hour ring buffer.
- On every `on_update` call, old values (older than 24 hours) are dropped and the current value is appended.
- `minV`/`maxV` are recomputed over the whole buffer, so even if the device has been running for less than 24 hours they reflect the available period.
- Hourly averages are computed by epoch hour number (`time_ms() / 3600000`). For each of the last 24 hours that has data, the average is returned; empty hours are `nil`.
- `avg_h_1` … `avg_h_24` are ordered from oldest to newest: `avg_h_1` is 24 hours ago, `avg_h_24` is the current hour.

**Tuning.**

- `SAMPLES_PER_HOUR` does not affect accuracy, only the `MAX_SAMPLES` safety cap. Increase it if the poll period is very short.
- For more compact storage you could average values inside each hour directly in the buffer, but then you lose the ability to recalculate the 24-hour min/max.
- To persist history across reboots, enable **Keep state** on the `lua/SCRIPT` element. However, tables in `state` are not serialized automatically; for long-term storage use a virtual `INPUT` with JSON via `json_encode`/`json_decode`.

## 15. Subscribing to MQTT with data validity control

**Goal.** Receive humidity from another SensorHub over MQTT, track the last reception time and mark the reading invalid if no fresh data arrives within the configured timeout.

```lua
local timeout_ms = 20000

local ok, err = mqtt_subscribe("/SensorHUB/fd/custom/6055F9F6F754")
if not ok then
  log("MQTT subscribe error: " .. tostring(err))
end

function on_mqtt_message(topic, payload, data)
  local humidity = data and data.SCD40x and data.SCD40x.humidity
  if type(humidity) == "number" then
    state.humidity = humidity
    state.humidity_received_at = time_ms()
  end
end

function on_update()
  local received_at = state.humidity_received_at or 0
  local lastT = (time_ms() - received_at) / 1000
  if received_at ~= nil and time_ms() - received_at <= timeout_ms then
    return { humidity = state.humidity, valid = 1, last = lastT }
  end

  state.humidity = nil
  return { valid = 0, last = lastT }
end
```

**How it works.**

- `mqtt_subscribe` runs when the script loads. The topic in the example is the full JSON telemetry of another SensorHub; replace `6055F9F6F754` with your device's MAC or use a wildcard.
- `on_mqtt_message` is called for every incoming message. `payload` is the raw string, `data` is a table if the payload parses as JSON. The check `type(humidity) == "number"` ensures the value is actually a number, not `null`, a string or a missing field.
- `time_ms()` is monotonic time since boot in milliseconds. Storing it in `state` lets us know exactly when the last correct data arrived.
- `on_update` returns `humidity` only while the data is fresh. After the timeout it returns `valid = 0`, and `last` shows how many seconds ago the last correct message arrived. This is convenient to see on the element card and to use in automations.

**Note.** `mqtt_subscribe` supports the `+` and `#` wildcards. Incoming messages are queued; when the queue overflows, old messages are dropped. More on MQTT subscriptions is on the [MQTT](https://github.com/avaksru/SensorHub/wiki/EN-MQTT) page.

## Command reference

| Command | Purpose |
|---|---|
| `log(...)`, `print(...)` | journal entries (visible via the **Test** button) |
| `sensors[id].attr` / `read(id)` | latest readings of any element |
| `virtual_get(id)` / `virtual_set(id, v)` | reading / writing virtual elements |
| `thermostat_set(id, running, target, hysteresis)` | change virtual thermostat runtime parameters |
| `mqtt_publish(topic, s)` / `mqtt_connected()` | publishing / connection status |
| `mqtt_subscribe(topic)` / `on_mqtt_message(topic, payload, data)` | MQTT subscription / incoming message handler |
| `gpio_mode(p, 'in'\|'in_pu'\|'in_pd'\|'out')` | pin configuration |
| `gpio_read(p)` / `gpio_write(p, 0\|1)` | pin reading / writing |
| `adc_read(p)` | raw ADC value, 0..4095 |
| `time()`, `time_ms()` | UNIX time in seconds / ms since start |
| `date_str(fmt)`, `os.date()` | local time (e.g. `'%H:%M'`) |
| `sync_time()` | restarting time sync |
| `json_encode(t)`, `json_decode(s)` | table ↔ JSON string (no rounding; a fixed number of digits — `string.format`, example No. 8) |
| `state`, `tick`, `self.id`, `self.script` | storage / run counter / the script's ID and file |

---
**Back:** [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts) · **Next:** [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects)