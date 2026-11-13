# MQTT

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/ru/MQTT) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/en/MQTT)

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

An example of publishing a separate value is given in recipe No. 9 on the [Script Examples](https://github.com/avaksru/SensorHub/wiki/en/Lua-Script-Examples) page.

**Important.** Readings are stored as float32 numbers — `json_encode` prints them with a tail (e.g. `21.40000095`). If a fixed number of digits is required, assemble the JSON manually via `string.format` — rounding works only that way; see recipe No. 8 in [Script Examples](https://github.com/avaksru/SensorHub/wiki/en/Lua-Script-Examples).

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
**Back:** [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/en/LED-Effects) · **Next:** [Troubleshooting and FAQ](https://github.com/avaksru/SensorHub/wiki/en/Troubleshooting-and-FAQ)