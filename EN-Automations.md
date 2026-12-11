# Automations

Automation lets the device act on its own: for example, send an alert when the temperature gets too high or turn on the lights at a set time.

## Where to configure

On the Automations tab press the button to create a new automation. The «New automation» dialog opens.

## Main fields

| Field | What to enter | Example |
|---|---|---|
| Name | Automation name for convenience | termo alarm |
| Active | Whether the automation is enabled now | On |
| Log | Whether to write triggers to the log | Off |

## Triggers (what starts the automation)

A trigger is an event after which the device checks conditions and executes an action.

| Trigger button | When it fires |
|---|---|
| + PROPERTY | When a sensor reading changes |
| + MQTT | When an MQTT message arrives |
| + STATE | When internal state changes |
| + TIME | At a set time (e.g. 22:00) |
| + INTERVAL | Every N seconds |
| + STARTUP | When the device boots |

### Example trigger: sensor

After pressing **+ PROPERTY** fill in:

| Field | Example |
|---|---|
| Sensor / property | SCD40 / temperature |
| Condition | above |
| Value | 18 |
| Trigger name | overheat |

This means: the automation runs when the temperature rises above 18 degrees.

## Conditions (extra check)

A condition limits when the automation fires. For example, only at night.

| Field | Example |
|---|---|
| Condition | below |
| Time | 22:00 |

## Actions (what the device does)

An action runs if the trigger fired and conditions are met.

| Action button | What it does |
|---|---|
| + PROPERTY | Change a sensor/element value |
| + MQTT | Send an MQTT message |
| + STATE | Save internal state |
| + DELAY | Wait a few seconds |
| + THERMOSTAT | Change virtual thermostat parameters |
| + LUA | Run a Lua script |

### Example action: sending MQTT

After pressing **+ MQTT** fill in:

| Field | Example |
|---|---|
| TOPIC | alarm |
| MESSAGE | temperature high |
| Trigger name | overheat |

The device will send the message «temperature high» to topic `alarm`.

### Example action: thermostat control

After pressing **+ THERMOSTAT** fill in:

| Field | Example |
|---|---|
| Thermostat ID (endpoint) | floor_thermo |
| running | false |
| target | 21 |

The device will stop thermostat `floor_thermo` and set its target to 21 °C. The fields `running`, `target`, `hysteresis` are optional: blank fields leave the previous value unchanged. See the [Virtual Thermostat](https://github.com/avaksru/SensorHub/wiki/EN-Thermostat) page for details.

## Complete example

Automation «termo alarm»:

- **Trigger:** sensor SCD40, property temperature, condition `above`, value `18`
- **Condition:** time `below 22:00`
- **Action:** MQTT, topic `alarm`, message `temperature high`

Result: if the temperature is above 18 and the time is before 22:00, the device will send an alert.

## Templates in actions

Action values can use templates like `{{ name | property }}`; for example `{{ bme1 | temperature }}` will be replaced with the current `temperature` of sensor `bme1`.

Read about all template types (`{{ ... }}` and `[[ ... ]]`) on the [Templates in Automations](https://github.com/avaksru/SensorHub/wiki/EN-Templates) page.

## Buttons at the bottom

- **Save** — create the automation
- **Import JSON** — load settings from a file
- **Cancel** — close without saving

---

**Back:** [Graphs](https://github.com/avaksru/SensorHub/wiki/EN-Graphs) · **Next:** [Templates](https://github.com/avaksru/SensorHub/wiki/EN-Templates)



