# MQTT

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-MQTT) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-MQTT)

## About the protocol

MQTT is a messaging protocol built on the publisher–subscriber model:

- Messages are passed through a **broker** — a server (the Mosquitto program, a Home Assistant integration, a cloud service);
- A **topic** is the message's address, e.g. `/sensorhub/kitchen/temp`;
- Devices **publish** messages into topics; home systems read them.

SensorHub sends your messages to the broker over Wi-Fi.

## Step 1. Preparing a broker

If no broker exists, install the **Mosquitto** add-on in Home Assistant or the Mosquitto program on a dedicated network node. With an existing broker proceed to Step 2.

## Step 2. Configuring the device

1. Open the panel → the **Connection** tab → the **MQTT** card
2. Fill in:
   - **Broker URI** — the broker address, e.g. `mqtt://192.168.1.10:1883`
   - **User name**, **Password** — if the broker requires authentication
   - **Topic prefix** — `/sensorhub` by default
3. Enable the **Enable MQTT** toggle
4. Press **Save**

The connection state is shown by the card title: a green indicator means connected.

## Step 3. Publishing data from a script

**Important.** The device publishes nothing on its own — topics and message formats are defined entirely by your scripts. A reporter example (once per period — the whole telemetry as a single JSON message):

```lua
-- mqtt.lua: add a lua/SCRIPT element, File: mqtt.lua, Poll period: 10000
function on_update()
  if not mqtt_connected() then return nil end
  mqtt_publish('/sensorhub/all', json_encode(sensors))
  return nil
end
```

An example of publishing a separate value is given in recipe No. 9 on the [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples) page.

**Important.** Readings are stored as float32 numbers — `json_encode` prints them with a tail (e.g. `21.40000095`). If a fixed number of digits is required, assemble the JSON manually via `string.format` — rounding works only that way; see recipe No. 8 in [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples).

## Receiving data from MQTT (subscriptions)

The device can not only publish but also **subscribe** to external topics. Subscriptions are configured in a Lua script.

### Functions

- `mqtt_subscribe(topic)` — subscribe to a topic. Returns `true` or `nil, error`. Can be called from `on_update()`; it is convenient to do it once, for example by checking a flag in `state`.
- `on_mqtt_message(topic, payload, data)` — called when a message arrives. `payload` is a string, `data` is a table if the payload parses as JSON, otherwise `nil`.

MQTT wildcards are supported:

- `+` — one level, e.g. `/sensorhub/+/temp`;
- `#` — multi-level, e.g. `/sensorhub/kitchen/#`.

Subscriptions are stored inside the device and automatically restored after reconnecting to the broker.

### Example: reading humidity with validity control

Often you need to receive data from another device and also make sure it is still fresh. The script below:

- subscribes to JSON messages from another SensorHub;
- extracts humidity from the `SCD40x` object;
- records the last reception time (`state.humidity_received_at`);
- returns the reading only if no more than `timeout_ms` have passed since reception;
- if the data is stale, returns `valid = 0` and the time since the last successful reception (`last`, in seconds).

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

- `on_mqtt_message` is called for every incoming message on a subscribed topic. `data` is a table if the payload parses as JSON; otherwise `nil`. The check `type(humidity) == "number"` filters out `null`, missing fields and non-numeric values.
- `time_ms()` returns milliseconds since device boot (monotonic time). The difference between the current moment and `received_at` shows how fresh the data is.
- When `timeout_ms` (20 s in the example) expires, the script returns `valid = 0`. This is handy for visual monitoring: the element card will show `valid = 0`, while `last` tells how many seconds ago the last correct message arrived.

**Lifetime.** The subscription is made once when the script first loads. Subscriptions are restored automatically after reconnecting to the broker.

### Limitations

- Incoming MQTT messages for Lua are queued; when the queue overflows (more than 16 messages), old messages are dropped.
- `on_mqtt_message` runs in the same Lua task as `on_update`, so keep processing fast.

## Device status over MQTT (LWT)

The device publishes its status to a topic built from the topic prefix and the client id (device MAC address):

```
<prefix>/device/sensorhub/<client_id>
```

For example, with prefix `/sensorhub` and MAC `AABBCCDDEEFF`:

```
/sensorhub/device/sensorhub/AABBCCDDEEFF
```

Messages:

- `{"status":"online"}` — sent when the device connects (retain=1);
- `{"status":"offline"}` — the LWT message that the broker will publish automatically if the device disconnects unexpectedly.

This topic is generated automatically; you do not need to configure it. When HOMEd integration is used, commands are received on `<prefix>/command/custom`.

## About topics

- Topic names are defined by the user; the prefix from settings is a recommendation, not a restriction;
- To manage topics through a single constant:

```lua
local PRE = '/sensorhub'
mqtt_publish(PRE .. '/kitchen/temp', '21.4')
```

- Each device connects to the broker with a unique client id, formed automatically from the MAC address.

## Home Assistant integration

1. In Home Assistant enable the broker (the Mosquitto add-on) and the MQTT integration
2. In SensorHub set `mqtt://<HA-server>:1883` and the Home Assistant credentials
3. Add the reporter script (Step 3)
4. In Home Assistant: Settings → Devices & services → "Add integration" → MQTT → configure an MQTT sensor manually:

```yaml
# configuration.yaml: the value is read from the topic
mqtt:
  sensor:
    - name: "Kitchen temperature"
      state_topic: "/sensorhub/kitchen/temp"
      unit_of_measurement: "°C"
```

**Note.** A single JSON message per period (`json_encode`) parsed by template sensors is also possible; pinpoint topics, as in recipe No. 9, are simpler to start with.

---
**Back:** [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects) · **Next:** [Troubleshooting and FAQ](https://github.com/avaksru/SensorHub/wiki/EN-Troubleshooting-and-FAQ)