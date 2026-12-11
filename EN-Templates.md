# Templates in automations

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Templates) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Templates)

Templates let you insert dynamic values into automation actions and conditions. Two syntax forms:

- `{{ key }}` — text substitution of a value (string)
- `[[ expression ]]` — evaluation of a simple arithmetic expression (number)

Templates are evaluated when the action runs and can reference automation states, MQTT messages, sensors and trigger context.

## `{{ key }}` syntax

Format: `{{ key | extra_param }}` — an extra parameter can follow the pipe symbol.

| Key | Parameter | Purpose | Example |
|---|---|---|---|
| `state` | state name | Internal automation state value | `{{ state | mode }}` |
| `mqtt` | topic|field | JSON field from the given MQTT topic | `{{ mqtt | home/sensor/temperature }}` |
| `triggerName` | — | Name of the trigger that fired the automation | `{{ triggerName }}` |
| `triggerEndpoint` | — | Trigger endpoint (e.g. `SensorHub/bme1`) | `{{ triggerEndpoint }}` |
| `triggerProperty` | — | Trigger property (e.g. `temperature`) | `{{ triggerProperty }}` |
| `sensor/property` | — | Reading of any element (format `name | property`) | `{{ bme1 | temperature }}` |

### Example: using state in an action

```json
{
  "type": "property",
  "endpoint": "SensorHub/lamp",
  "property": "value",
  "value": "{{ state | brightness }}"
}
```

Here the current value of the automation state `brightness` is substituted.

### Example: substituting a sensor reading

```json
{
  "type": "mqtt",
  "topic": "home/display",
  "message": "Температура: {{ bme1 | temperature }} °C"
}
```

The current value of `bme1/temperature` is inserted into the MQTT message.

## `[[ expression ]]` syntax

Evaluates a simple arithmetic expression with two operands and one operator `+`, `-`, `*`, `/`. Result is a number.

| Expression | Result |
|---|---|
| `[[ 10 + 5 ]]` | `15` |
| `[[ 100 - 25 ]]` | `75` |
| `[[ 3 * 4 ]]` | `12` |
| `[[ 100 / 3 ]]` | `33.333...` |

### Example: offsetting a value

```json
{
  "type": "property",
  "endpoint": "SensorHub/heater_setpoint",
  "property": "value",
  "value": "[[ {{ bme1 | temperature }} + 2 ]]"
}
```

The value is set 2 degrees above the current temperature.

## Practical examples

### Example 1. Insert a sensor value into an MQTT action

**Goal.** When temperature exceeds a threshold, send an MQTT message with the current value.

Automation:

```json
{
  "name": "Тревога температуры",
  "triggers": [
    {
      "type": "property",
      "endpoint": "SensorHub/bme1",
      "property": "temperature",
      "above": 30,
      "name": "Перегрев"
    }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "mqtt",
      "topic": "home/alert/temp",
      "message": "Температура {{ bme1 | temperature }} °C превысила 30 °C!",
      "retain": false
    }
  ]
}
```

### Example 2. Use trigger name in a log/message

**Goal.** Send different messages depending on which trigger fired.

```json
{
  "name": "Универсальная тревога",
  "triggers": [
    { "type": "property", "endpoint": "SensorHub/bme1", "property": "temperature", "above": 30, "name": "Overheat" },
    { "type": "property", "endpoint": "SensorHub/bme1", "property": "humidity", "above": 80, "name": "Humidity" }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "mqtt",
      "topic": "home/alert",
      "message": "Сработал триггер: {{ triggerName }}",
      "retain": false
    }
  ]
}
```

### Example 3. Math expression in an action threshold

**Goal.** Set target temperature 1.5 °C above current.

```json
{
  "type": "property",
  "endpoint": "SensorHub/target_temp",
  "property": "value",
  "value": "[[ {{ bme1 | temperature }} + 1.5 ]]"
}
```

### Example 4. Read automation state in a template

**Goal.** Use saved state `night_mode` to control lighting.

```json
{
  "type": "property",
  "endpoint": "SensorHub/lamp",
  "property": "value",
  "value": "{{ state | night_mode }}"
}
```

Where `night_mode` is a state previously set by a `state` action.

### Example 5. Combined template with sensor and state

**Goal.** Compute the switch-on threshold as current temperature plus an offset from state.

```json
{
  "type": "property",
  "endpoint": "SensorHub/ac_setpoint",
  "property": "value",
  "value": "[[ {{ bme1 | temperature }} + {{ state | temp_offset }} ]]"
}
```

## Tips

- If the substituted value is missing (sensor not polled, state not set), the template expands to an empty string or `0`.
- For complex calculations use a Lua script instead of a `[[ ... ]]` template.
- `{{ ... }}` templates also work in `pattern` conditions.

---

**Back:** [Automations](https://github.com/avaksru/SensorHub/wiki/EN-Automations)
