# Virtual Thermostat

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Thermostat) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Thermostat)

The virtual thermostat (`virtual` → `THERMOSTAT_H`) controls a heater, cooler or any other actuator based on the temperature reported by any sensor in the system. It has no GPIO of its own: it reads temperature from one element and switches another element — a GPIO output (`PIN` / `GPIO_out`) or a virtual switch (`SWITCH`).

## How it works

The thermostat uses **hysteresis** around the target temperature to avoid rapid toggling near the setpoint.

- **Target temperature** `target` — the desired temperature.
- **Hysteresis** `hysteresis` — the dead band around the target.
- While the thermostat is **stopped** (`running = false`), the output is always off.
- When running (`running = true`):
  - if the output is **off** and the temperature drops to `target − hysteresis`, the output **turns on**;
  - if the output is **on** and the temperature rises to `target + hysteresis`, the output **turns off**.

Example: `target = 22 °C`, `hysteresis = 1 °C`. Heating will turn on at 21 °C and turn off at 23 °C.

## Creating a thermostat

1. Make sure the system already has:
   - a temperature sensor element (e.g. `bme1`, `scd1`, `ds1`);
   - a controllable output element (`PIN` for a relay on GPIO, or a virtual `SWITCH`).
2. Open the **Sensors** tab → **＋ Add sensor**.
3. Choose:
   - **Driver** — `virtual`;
   - **Type** — `THERMOSTAT_H`.
4. Fill in the fields:

| Field | Purpose | Example |
|---|---|---|
| **ID** | unique thermostat identifier | `floor_thermo` |
| **Poll period** | how often to check temperature, ms | `5000` |
| **Temperature sensor** | ID of the source temperature element | `bme1` |
| **Temperature attribute** | telemetry field (usually `temperature`); if left empty the thermostat will look for `temperature`, `temp`, `t` or `value` | `temperature` |
| **Controlled output** | ID of a `PIN` or `SWITCH` element | `relay_floor` |
| **Target temperature** | initial `target` value | `22.0` |
| **Hysteresis** | initial `hysteresis` value | `1.0` |
| **Keep state** | if enabled, the runtime state (`target`, `hysteresis`, `running`) is saved to device memory and survives reboot | on |

5. Press **Save**.

The thermostat card shows the current temperature, editable target/hysteresis fields, status (`running`/`stopped`, output `ON`/`OFF`) and **Start** / **Stop** buttons.

## Control in the web interface

- To change `target` and/or `hysteresis`, enter the values in the card and press **✔ Apply**.
- To pause, press **⏹ Stop**. The thermostat turns the output off and stops reacting to temperature.
- To resume, press **▶ Start**.

The buttons and fields call the API `POST /api/thermostat`:

```json
POST /api/thermostat
{
  "id": "floor_thermo",
  "running": true,
  "target": 22.5,
  "hysteresis": 0.5
}
```

Missing fields keep the previous value, so you can change only `target` without touching `running` and `hysteresis`.

## Control from Lua

Any Lua script can call `thermostat_set(id, running, target, hysteresis)`. The parameters `running`, `target`, `hysteresis` are optional: pass `nil` to leave a value unchanged.

```lua
-- Start the thermostat and set target/hysteresis at once
thermostat_set("floor_thermo", true, 24.0, 0.5)

-- Change only the target temperature, keep running and hysteresis as is
thermostat_set("floor_thermo", nil, 22.0, nil)

-- Stop the thermostat (output will turn off)
thermostat_set("floor_thermo", false)

-- React to temperature: turn heating off when it gets too hot
function on_update()
  local t = sensors.bme1 and sensors.bme1.temperature
  if t and t > 26 then
    thermostat_set("floor_thermo", false)
  elseif t and t < 19 then
    thermostat_set("floor_thermo", true, 22.0, 1.0)
  end
  return nil
end
```

## Control through automations

Automations support the **＋ thermostat** action. It changes the runtime parameters of the selected thermostat. The `endpoint` field is the thermostat ID.

### Example 1. Lower temperature at night

- **Trigger:** `TIME` 23:00
- **Action:** `thermostat`, endpoint `floor_thermo`, `target` = 18

### Example 2. Stop heating when a window opens

- **Trigger:** `PROPERTY` → element `window`, property `state`, condition `equals`, value `1`
- **Action:** `thermostat`, endpoint `floor_thermo`, `running` = `false`

### Example 3. Turn heating on in the morning

- **Trigger:** `TIME` 07:00
- **Action:** `thermostat`, endpoint `floor_thermo`, `running` = `true`, `target` = 22

### Example 4. Keep comfortable temperature on weekdays

Two automations with a `Week` condition:

- Weekdays 06:00 — `target` = 22;
- Weekends 09:00 — `target` = 21.

## Weather-dependent thermostat (THERMOSTAT_W)

Besides the hysteresis thermostat there is a virtual element **THERMOSTAT_W**. It does not drive equipment directly; instead it calculates the supply-water temperature using an equithermal curve based on the outdoor temperature.

### Formula

```
T_supply = T_setpoint + curve × (T_setpoint − T_outdoor) + factor × (T_setpoint − T_room)
```

- `T_setpoint` — desired indoor temperature (from a virtual `INPUT`, optional);
- `T_outdoor` — outdoor temperature (required);
- `T_room` — indoor temperature (optional);
- `curve` — equithermal curve value (0.1–5.0);
- `factor` — influence coefficient of the difference between setpoint and room temperature (0–10, default 1.0).

If no setpoint element is configured, the calculation uses the base value of 20 °C.

### Creating

**Sensors → ＋ Add sensor** → Driver `virtual` → Type `THERMOSTAT_W`.

| Field | Purpose | Example |
|---|---|---|
| **ID** | unique identifier | `weather_thermo` |
| **Poll period** | how often to recalculate, ms | `60000` |
| **Outdoor sensor** | ID + attribute of outdoor temperature | `outdoor` / `temperature` |
| **Room sensor** | ID + attribute of indoor temperature (optional) | `room` / `temperature` |
| **Setpoint** | ID + attribute of a virtual `INPUT` with target temperature (optional) | `setpoint` / `value` |
| **Room factor** | ID + attribute of a virtual `INPUT` with the `factor` coefficient (optional) | `room_factor` / `value` |
| **Curve** | initial `curve` value (0.1–5.0) | `1.2` |
| **Keep state** | save `running`, `curve`, `factor` to memory | on |

### Control

The card lets you start/stop the element and change `curve` and `factor`. Via API:

```json
POST /api/thermostat
{
  "id": "weather_thermo",
  "running": true,
  "curve": 1.2,
  "factor": 1.0
}
```

From Lua use `weather_thermostat_set(id, running, target, hysteresis, curve, factor)`. Pass `nil` for parameters you do not want to change:

```lua
-- change only curve and factor
weather_thermostat_set("weather_thermo", nil, nil, nil, 1.3, 0.8)
```

### THERMOSTAT_W telemetry

| Attribute | Meaning |
|---|---|
| `outdoor` | outdoor temperature |
| `room` | room temperature (if configured) |
| `target` | setpoint temperature (if configured) |
| `supply` | calculated supply temperature |
| `curve` | current curve |
| `factor` | current factor |
| `running` | whether the element is running: `1` = yes, `0` = stopped |

## Important notes

- **Hysteresis is required:** even with `0`, switching happens exactly at `target`. For relays, use at least `0.3…1 °C`.
- **The temperature sensor must update:** if the source goes offline, the thermostat leaves the output state unchanged.
- **The `running` state:** when stopped, the output is guaranteed to turn off (for `THERMOSTAT_W` the calculation stops).
- **State persistence:** the **Keep state** option affects only the runtime state. The configured `target` and `hysteresis` (or `curve`) are used when no runtime state has been written yet.
- **Virtual SWITCH as output:** useful when the load is controlled from several places. The thermostat toggles the `SWITCH`; another script or automation then drives the GPIO based on that `SWITCH`.
- **Multiple thermostats:** any number of virtual thermostats (`THERMOSTAT_H` and `THERMOSTAT_W`) is allowed; each must have a unique `ID`.

## THERMOSTAT_H telemetry

The thermostat exposes the following attributes (when MQTT/HTTP publishing is configured):

| Attribute | Meaning |
|---|---|
| `temperature` | temperature from the source sensor |
| `target` | current target temperature |
| `hysteresis` | current hysteresis |
| `state` | output state: `1` = ON, `0` = OFF |
| `running` | whether the thermostat is running: `1` = yes, `0` = stopped |

---
**Back:** [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples) · **Next:** [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects)

