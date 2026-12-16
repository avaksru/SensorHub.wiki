# Sensors and Elements

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Sensors-Setup) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Sensors-Setup)

## Sensors

Each sensor is represented by one card in the panel. Connection is made via the **I2C** bus (power, ground, data lines SDA and SCL; several sensors may share one bus), via **1-Wire** (several thermometers on one line) or through a single pin.

| Device | Type in the form | Readings |
|---|---|---|
| BME280 (I2C) | `esp_iot` / `BME280` | temperature, humidity, pressure |
| AHT20 (I2C) | `esp_iot` / `AHT20` | temperature, humidity |
| SHT3x / SHT4x (I2C) | `esp_iot` / `SHT3x`·`SHT4x` | temperature, humidity |
| SCD40 / SCD41 (I2C) | `esp_iot` / `SCD40`·`SCD41` | CO₂ (ppm), humidity, temperature |
| NTC thermistor + resistor (pin) | `esp_iot` / `NTC` | temperature |
| Built-in chip sensor | `builtin` / `ESP_TEMP` | chip temperature |
| A module on a pin | `builtin` / `ADC` | a raw 0..4095 value |
| DS18B20 (1-Wire) | `onewire` / `DS18B20` | temperature (several on one bus) |
| User script | `lua` / `SCRIPT` | the values returned by the script |

### Example: DS18B20

1. Wire it: `VCC` to `3.3V`, `GND` to `GND`, `DATA` to the selected pin (e.g. `GPIO 4`); a **4.7 kΩ** resistor between `DATA` and `3.3V`
2. **＋ Add sensor** → Driver `onewire`, Type `DS18B20`, GPIO `4`, ID `ds_room`
3. Press **✔ Save**

**Note.** With several DS18B20 sensors the first detected one is used by default (index `0`). To select an individual sensor enter its **ROM address** (16 hexadecimal characters).

### Example: an NTC thermistor

An NTC thermistor is wired into a resistive divider with a second (ballast) resistor; the midpoint is connected to an ADC pin.

1. Wire the divider to a pin (e.g. `GPIO 5`)
2. **＋ Add sensor** → Driver `esp_iot`, Type `NTC`, GPIO `5`
3. Enter the parameters from the thermistor specification:
   - **Circuit**: `1` — NTC on the power side, `2` — NTC on the ground side;
   - **R25** — nominal resistance at 25 °C (usually `10000`);
   - **Beta** — the coefficient from the specification (usually `3950`);
   - **Ballast resistor** — the second resistor's resistance (usually `10000`)
4. Press **✔ Save**

## Output elements

| Type | Purpose |
|---|---|
| `builtin` / `PIN` | driving a pin (1/0) — connection of a relay module, a fan, lighting |
| `builtin` / `GPIO_IN` | reading an input — a button, a door reed switch, a contact output of a motion sensor |

### Example: a relay on GPIO 6

1. Wire the relay module: `VCC` to `5V`, `GND` to `GND`, `IN` to `GPIO 6`
2. **＋ Add sensor** → Driver `builtin`, Type `PIN`, GPIO `6`, ID `lamp1`
3. If the relay activates at a low signal level (a common circuit) — enable **Invert**
4. Press **✔ Save** — the card receives **ON / OFF** buttons

### Example: a reed switch on GPIO 7

1. Wire the reed switch between `GPIO 7` and `GND`
2. **＋ Add** → `builtin` / `GPIO_IN`, GPIO `7`
3. **Input mode**: pull-up; **Active level**: your level meaning "on"; **Debounce**: `50` ms
4. Press **✔ Save**

**The “?” button on the card.** Every card has a **?** button next to its title. Hovering over it shows a tooltip with the driver, type, wiring, poll period, units and Lua read examples. For virtual elements (`INPUT`, `SWITCH`, `THERMOSTAT_H`) the tooltip also shows the relevant Lua function.

## Virtual elements

Intended for scripts and manual value entry:

- **`INPUT`** — an input field (a number or text): a factor, a target temperature etc.; numeric values are available to scripts as numbers;
- **`SWITCH`** — a software toggle in the panel (value `1`/`0`).
- **`THERMOSTAT_H`** — hysteresis virtual thermostat: switches the output on/off when the temperature deviates from the target by the hysteresis value. Controlled via `thermostat_set`.
- **`THERMOSTAT_W`** — weather-dependent virtual thermostat: calculates the supply-water temperature using an equithermal curve based on the outdoor temperature. Controlled via `weather_thermostat_set`.
- **`THERMOSTAT_PID`** — PID virtual thermostat: smooth output power regulation 0–100 % using the PID algorithm (GyverPID) with auto-tuning. Controlled via `pid_set`.

Both types provide a **Keep state** checkbox: when enabled, the value is written to non-volatile memory and restored after a reboot.

**Recommendation.** A `SWITCH` toggle conveniently serves as an automation permission flag: a script controls the lighting only when the toggle is active. An example is given in [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples).

## Common element parameters

| Parameter | Purpose |
|---|---|
| **Poll period** (ms) | the sensor poll interval; the standard value is 5000, 30000 is acceptable for CO₂, 200–1000 for buttons |
| **MQTT/API precision** | number of fractional digits for each attribute when publishing (0–6; default 2). Set via the attribute letter buttons on the card — e.g. **T** for `temperature` |
| **Attribute order** | display order of readings; the **⇑** button on an attribute row moves it to the top |

---
**Back:** [Web Interface](https://github.com/avaksru/SensorHub/wiki/EN-Web-Interface) · **Next:** [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts)