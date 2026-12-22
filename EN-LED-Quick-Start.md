# LED: Quick Start

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-LED-Quick-Start) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-LED-Quick-Start)

SensorHub can drive two kinds of LEDs:

- A **plain RGB LED** — three pins R, G, B plus a common GND/anode. Wired to three GPIOs and driven by PWM.
- An **addressable WS2812 strip or matrix** (NeoPixel) — one data wire, up to **512 LEDs**.

All examples use the **Scripts** tab: create a file `led.lua`, save it, and bind it to a `lua` / `SCRIPT` element.

---

## 1. Turn on a single LED

### Wiring (common cathode)

| LED pin | GPIO |
|---|---|
| R (red) | 10 |
| G (green) | 11 |
| B (blue) | 14 |
| Common (longer leg / common cathode) | GND |

### Script

```lua
-- led.lua: one-time setup
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{
      mode = "pwm",
      r = 10, g = 11, b = 14,
      brightness = 50
    }
    initialized = true
  end

  -- Turn on white light
  rgb_set(255, 255, 255)
  return { value = 1 }
end
```

**How it works:**
- `rgb_setup{...}` — configures pins and overall brightness.
- `rgb_set(r, g, b)` — sets the colour (0–255).
- `rgb_power(false)` — fully turns the LED off.

---

## 2. Change colour, brightness and warmth

### Brightness

```lua
rgb_brightness(30)   -- 30 % brightness
```

### Colour in different formats

```lua
-- RGB
rgb_set(255, 0, 0)            -- red

-- HEX
rgb_hex("#ff0000")            -- red
rgb_hex("#ffcc88")            -- warm light

-- HSV: hue 0..360, saturation 0..1, value 0..1
rgb_hsv(120, 1, 1)            -- green
rgb_hsv(30, 0.8, 1)           -- warm orange
```

### Warm and cool white

Plain RGB LEDs cannot produce real white, but you can approximate it:

```lua
-- Warm white (more red and green, less blue)
rgb_set(255, 180, 80)

-- Cool white (more blue)
rgb_set(200, 220, 255)

-- Via HSV: low saturation + desired hue
rgb_hsv(40, 0.3, 1)   -- warm
rgb_hsv(220, 0.2, 1)  -- cool
```

### Useful template: smooth brightness change

```lua
local initialized = false
local dir = 1
local b = 10

function on_update()
  if not initialized then
    rgb_setup{ mode = "pwm", r = 10, g = 11, b = 14 }
    rgb_set(255, 100, 0)   -- orange
    initialized = true
  end

  b = b + dir
  if b >= 90 then dir = -1 end
  if b <= 10 then dir = 1 end

  rgb_brightness(b)
  return { brightness = b }
end
```

---

## 3. Use built-in effects

### Simple effects (work with LED and strip)

| Effect | What it does |
|---|---|
| `none` | Static colour |
| `blink` | Blinking |
| `breathe` | Smooth brightness "breathing" |
| `rainbow` | Flowing colours |
| `chase` | Running wave |
| `fadein` / `fadeout` | Smooth on/off transition |

Example:

```lua
rgb_setup{ mode = "ws2812", pin = 4, count = 10 }
rgb_effect("rainbow", { period = 3000, brightness = 30 })
```

### Effects for strips and matrices

| Effect | What it does |
|---|---|
| `sunrise` | Sunrise from dark red to warm white |
| `sunset` | Sunset and smooth turn-off |
| `stairs_on` | Lights up "steps" one by one |
| `stairs_off` | Dims "steps" one by one |
| `aurora` | Northern lights |
| `fire` | Flame |
| `lava` | Lava breathing |
| `waterfall` | Flowing water |
| `ripple` | Circular ripple from centre |
| `wave_2d` | Colour waves |
| `rainbow_waves` | Rainbow waves |

Example:

```lua
rgb_setup{
  mode = "ws2812", pin = 4,
  cols = 8, rows = 8,
  layout = "snake",
  brightness = 20, gamma = true
}
rgb_effect("fire", { period = 2000, brightness = 25 })
```

### Stop and turn off

```lua
rgb_effect("none")      -- stop animation, keep static colour
rgb_power(false)        -- fully turn off
rgb_power(true)         -- turn back on
```

---

## 4. Effect parameters

Usually the second argument is a settings table:

```lua
rgb_effect("aurora", {
  period = 8000,        -- period in milliseconds (speed)
  brightness = 30,      -- overall brightness 0–100 %
  gamma = true          -- gamma correction
})
```

| Parameter | Purpose | Effects |
|---|---|---|
| `period` / `duration` | Time in milliseconds | All |
| `frequency` | Frequency in Hz (alternative to period) | All |
| `brightness` | Overall brightness 0–100 % | All |
| `gamma` | Gamma correction true/false | All |
| `color` | Base colour: `"#ffcc88"` or `{255,204,136}` | `stairs_on`, `fadein` |
| `steps` | Number of steps | `stairs_on`, `stairs_off` |
| `reverse` | Reverse direction | `stairs_on`, `stairs_off` |
| `power` | Turn output on/off | All |

**Note:** for one-shot effects (`sunrise`, `sunset`, `stairs_on`, `stairs_off`, `fadein`, `fadeout`) use `duration`. For looping effects (`aurora`, `fire`, `rainbow`) use `period`.

---

## 5. Auto-start LED script after reboot

To make the light turn on automatically after reboot:

1. Save the script in the **Scripts** tab.
2. Open **Sensors** tab → **＋ Add sensor**.
3. Driver — `lua`, Type — `SCRIPT`, file — `led.lua`, period — e.g. `1000` ms.

The script will run every second. The `initialized` flag prevents `rgb_setup` from being called repeatedly.

---

## 6. Test an 8×8 matrix

Save the [matrix_test.lua](https://github.com/avaksru/SensorHub/blob/main/docs/scripts/matrix_test.lua) example and press **Test**. The matrix will light up red, green, blue and white in turn, then go dark — this helps verify wiring and layout.

---

Ready-to-use examples and animations: [LED Lua examples](https://github.com/avaksru/SensorHub/wiki/EN-LED-Script-Examples).  
The full reference for all functions and effects: [Lights and Effects](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects).

---
**Back:** [Lua Scripting Basics](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Scripts) · **Next:** [LED Lua examples](https://github.com/avaksru/SensorHub/wiki/EN-LED-Script-Examples)