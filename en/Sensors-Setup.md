# Sensors & elements

> [[ru/Sensors-Setup|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

## Sensors (read only)

Every sensor is one card in the panel. Sensors come "with their own wire" — via the **I2C** bus (4 wires: power, ground, data SDA/SCL; many sensors can share one bus), via **1-Wire** (typically DS18B20: many thermometers on a single wire) or on a single pin.

| What to plug | Type in the form | What it shows |
|---|---|---|
| BME280 (I2C) | `esp_iot` / `BME280` | temperature, humidity, pressure |
| AHT20 (I2C) | `esp_iot` / `AHT20` | temperature, humidity |
| SHT3x / SHT4x (I2C) | `esp_iot` / `SHT3x`·`SHT4x` | temperature, humidity |
| SCD40 / SCD41 (I2C) | `esp_iot` / `SCD40`·`SCD41` | CO₂ (ppm), humidity, temperature |
| NTC thermistor + resistor (pin) | `esp_iot` / `NTC` | temperature |
| Chip's own thermometer | `builtin` / `ESP_TEMP` | chip temperature |
| Any module on a pin | `builtin` / `ADC` | a raw 0..4095 number |
| DS18B20 (1-Wire) | `onewire` / `DS18B20` | temperature (several on one wire) |
| Your script | `lua` / `SCRIPT` | whatever the script returns |

### Example: DS18B20 (one-wire thermometer)

1. Wire it: `VCC` → `3.3V`, `GND` → `GND`, `DATA` → any pin, e.g. `GPIO 4`; add a **4.7 kΩ** resistor between `DATA` and `3.3V`
2. **＋ Add sensor** → Driver `onewire`, Type `DS18B20`, GPIO `4`, ID `ds_room`
3. **✔ Save**

💡 *Several DS18B20 on one wire: by default the first found is used (index `0`). You may enter the individual **ROM address** (16 hex digits, visible in the journal) so each element reads its own sensor.*

### Example: an NTC thermistor (temperature from resistors)

An NTC is a resistor whose resistance drops as it warms up. It goes into a divider with a second ballast resistor (usually 10 kΩ); the midpoint goes to an ADC pin.

1. Wire the divider to a pin, e.g. `GPIO 5`
2. **＋ Add sensor** → Driver `esp_iot`, Type `NTC`, GPIO `5`
3. Enter your thermistor's parameters in plain words:
   - **Circuit**: `1` = NTC on the power side, `2` = NTC to ground (whichever matches your wiring)
   - **R25** — the thermistor's nominal resistance at 25 °C (usually `10000` = 10 kΩ)
   - **Beta** — from the datasheet, often `3950`
   - **Ballast resistor** — the second resistor's value (usually `10000`)
4. **✔ Save**

## Output elements (switch things on/off)

| Type | What it does |
|---|---|
| `builtin` / `PIN` | drives the chosen pin 1 / 0 — plug in a relay module, a fan, a light |
| `builtin` / `GPIO_IN` | reads the pin's input: a button, a door reed switch, a motion relay contact |

### Example: a relay on GPIO 6

1. Wire the relay module: `VCC` → `5V`, `GND` → `GND`, `IN` → `GPIO 6`
2. **＋ Add sensor** → Driver `builtin`, Type `PIN`, GPIO `6`, ID `lamp1`
3. If the relay works backwards (a very common case: it is ON when the pin is low) — enable **Invert**
4. **✔ Save** — the card gets **ON / OFF** buttons

### Example: a door reed switch on GPIO 7

1. Wire the reed switch between `GPIO 7` and `GND`
2. **＋ Add** → `builtin` / `GPIO_IN`, GPIO `7`
3. **Input mode**: `Pull-up` (door closed → the contact shorts the pin to 0); **Active level**: the level that means "on" for you; **Debounce**: `50` ms
4. **✔ Save**

## Virtual elements (no physics)

- **`INPUT`** — a text/number field: use it for factors, a target temperature, any text. Numbers become available to scripts as numbers
- **`SWITCH`** — a toggle in the panel: 1/0. Perfect as the "master allow" switch for a script

Both have a **Keep state** checkbox — the value is stored and survives a reboot (it is only written while the checkbox is on).

💡 *A virtual SWITCH makes a great "Automation enabled" flag: the script drives the light only when the switch allows it. Example: [[en/Lua-Script-Examples|Script examples]]*

## Common settings of any element

| Parameter | Meaning | Notes |
|---|---|---|
| **Poll period** (ms) | how often to read | 5000 is fine; 30000 for CO₂, 200–1000 for buttons/motion |
| **Hide (show)** | keep the card out of the list | the element keeps being read, for scripts and MQTT |
| **Attribute order** | what shows first | cosmetic |

➡ ⬅ [[en/Web-Interface|Back: Web interface]] · ➡ [[en/Lua-Scripts|Next: Lua scripts from zero]]