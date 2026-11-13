# MQTT

> [[ru/MQTT|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

## What MQTT is, plainly

MQTT is a "radio mail" for smart homes:

- there is a **broker** — a small post-office server (the Mosquitto program or a service in Home Assistant, or a cloud). All messages go through it;
- messages arrive in **topics** — mailbox addresses, e.g. `/sensorhub/kitchen/temp`;
- devices **publish** (send) messages into topics, and your smart home reads them.

SensorHub publishes your messages to the broker over Wi-Fi.

## Step 1. Get a broker

The one-click way — the **Mosquitto** add-on in Home Assistant, or the Mosquitto program somewhere on your network. If you have a broker already — go to Step 2.

## Step 2. Configure the device

1. Open the panel → the **Connection** tab → the **MQTT** card
2. Fill in:
   - **Broker URI** — the broker address, e.g. `mqtt://192.168.1.10:1883`
   - **User name**, **Password** — if the broker requires them
   - **Topic prefix** — default `/sensorhub` (see below)
3. Tick **Enable MQTT**
4. Press **Save**

The status sits next to the card title: a green dot = connected.

## Step 3. Publish data from a script

Important: the device **publishes nothing on its own** — topics and messages are entirely yours, from scripts. A reporter example (once per period — the whole telemetry as one JSON message):

```lua
-- mqtt.lua: add a lua/SCRIPT element, File: mqtt.lua, Poll period: 10000
function on_update()
  if not mqtt_connected() then return nil end
  mqtt_publish('/sensorhub/all', json_encode(sensors))
  return nil
end
```

For a pinpoint message — recipe #9 on [[en/Lua-Script-Examples|Script examples]].

## About topics

- You invent the topics; the prefix from the settings is only a hint, not mandatory
- A script can take the prefix from the settings so topics change in one place:

```lua
local PRE = '/sensorhub'
mqtt_publish(PRE .. '/kitchen/temp', '21.4')
```

- Each device identifies itself to the broker with a unique client name taken from its MAC — no collisions

## Connecting Home Assistant (the easy way)

1. In HA, enable the broker (Mosquitto add-on) and the MQTT integration
2. In SensorHub set `mqtt://<HA-host>:1883` with the HA login/password
3. Add the reporter script (Step 3)
4. In HA: Settings → Devices & services → "Add integration" → MQTT → configure manually — an "MQTT sensor":

```yaml
# configuration.yaml: the value comes from the topic
mqtt:
  sensor:
    - name: "Kitchen temperature"
      state_topic: "/sensorhub/kitchen/temp"
      unit_of_measurement: "°C"
```

💡 *A more advanced option: publish one JSON message per period (`json_encode`) and use template sensors in HA; but for a start pinpoint topics like recipe #9 are simpler.*

➡ ⬅ [[en/LED-Effects|Back: Lights & effects]] · ➡ [[en/Troubleshooting-and-FAQ|Next: Troubleshooting & FAQ]]