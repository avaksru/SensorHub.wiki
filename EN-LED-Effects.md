# Lights and Effects

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-LED-Effects) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-LED-Effects)

> **Beginners should start with [LED: Quick Start](https://github.com/avaksru/SensorHub/wiki/EN-LED-Quick-Start)** — it explains step by step how to turn on a single LED, change colour and brightness, start an effect and enable auto-start.  
> Ready-to-use scripts are collected on the [LED Lua Examples](https://github.com/avaksru/SensorHub/wiki/EN-LED-Script-Examples) page.

The device supports two LED types:

- A plain three-colour LED — three signal pins R, G, B (the `pwm` mode);
- An addressable WS2812 strip (NeoPixel) — one data wire, individual control of each LED, up to **512 units**, matrices supported (the `ws2812` mode).

The configuration is set by a `rgb_setup{...}` script — the settings remain in the user's file.

## Step 1. Describing the LEDs

A plain LED on pins 10, 11, 14 (R, G, B):

```lua
-- light.lua
rgb_setup{ mode='pwm', r=10, g=11, b=14, gamma=true }
```

A WS2812 strip: ten LEDs on pin 8:

```lua
-- light.lua
rgb_setup{ mode='ws2812', pin=8, count=10, gamma=true }
```

An 8×8 matrix on pin 8 (the "snake" layout):

```lua
rgb_setup{ mode='ws2812', pin=8, cols=8, rows=8, layout='snake', gamma=true }
```

Additional keys of the same call: `brightness=0..100`, `color='#ff8800'` (or `color={r=255,g=136,b=0}`), `effect='rainbow'`, `power=true|false`; for PWM LEDs in common-anode circuits — `invert=true`; for matrices — `flipx=true/flipy=true` (mirroring).

**Recommendation.** Save the `rgb_setup{...}` call in a `light.lua` file and add a Driver `lua` / `SCRIPT` element with a long period (60 s) — the configuration applies on the first run; or place `rgb_setup{...}` in the first frame of an animation script (the "hybrid" below).

## Step 2. Built-in effects

### Simple effects

| Name | Description |
|---|---|
| `none` | a static colour |
| `blink` | blinking |
| `breathe` | a smooth "breathing" |
| `rainbow` | flowing colours |
| `chase` | a running wave |
| `fadein` / `fadeout` | one smooth on/off transition over the given time |

### Extended effects for strips and matrices

| Name | Description | Type |
|---|---|---|
| `sunrise` | Sunrise from dark red to warm white | one-shot |
| `sunset` | Sunset and smooth turn-off | one-shot |
| `stairs_on` | Lights up "steps" one by one | one-shot |
| `stairs_off` | Dims "steps" one by one | one-shot |
| `aurora` | Northern lights | looping |
| `fire` | Flame | looping |
| `lava` | Lava breathing | looping |
| `waterfall` | Flowing water | looping |
| `ripple` | Circular ripple from centre | looping |
| `wave_2d` | Colour waves | looping |
| `rainbow_waves` | Rainbow waves | looping |

Control:

1. A colour: `rgb_set(255, 100, 0)`, `rgb_hex('#ff6400')` or `rgb_hsv(300, 0.8, 1)`
2. An effect: `rgb_effect('rainbow', 5000)` — a 5 s period (legacy syntax still works)
3. Extended call: `rgb_effect('aurora', {period=8000, brightness=30, gamma=true})`
4. A smooth turn-on: `rgb_effect('fadein', {duration=2000})`
5. Cutting the output entirely: `rgb_power(0)`; restoring: `rgb_power(1)`
6. Overall brightness: `rgb_brightness(30)` (30 %)

The full parameter list (`period`, `duration`, `frequency`, `brightness`, `gamma`, `color`, `steps`, `reverse`) and limitations are given in the [LED effects documentation](https://github.com/avaksru/SensorHub/blob/main/docs/led_effects.md) in the repository.

```lua
-- light.lua: the strip blinks red at 40 % brightness
rgb_setup{ mode='ws2812', pin=8, count=10, gamma=true, effect='blink', period=600 }
rgb_brightness(40)
```

## Step 3. Custom animations — `on_frame(fx)`

The `on_frame(fx)` function renders frames: `fx.px(x, y, r, g, b)` sets a pixel's colour, `fx.clear(r, g, b)` — the whole strip. It is called at 10–30 Hz.

A red pulse:

```lua
function on_frame(fx)
  local v = 128 + 127 * math.sin(fx.t / 700)   -- 1..255
  fx.clear(v, 0, 0)
end
```

A rainbow along the strip (HSV):

```lua
function on_frame(fx)
  for i = 0, fx.count - 1 do
    local hue = (fx.t / 5000 + i / fx.count) % 1 * 360
    fx.set_hsv(i, hue, 1, 1)
  end
end
```

A hybrid (configuration and animation in one file):

```lua
function on_frame(fx)
  if fx.frame == 1 then
    rgb_setup{ mode='ws2812', pin=8, count=30, gamma=true }
  end
  fx.clear(0, 0, 255)
end
```

## Step 4. Enabling an effect

- In the "Scripts" editor open the file with `on_frame` and press **▶ Enable**; pressing it again changes the effect;
- From another script: `rgb_effect('fx:blink.lua')` — the effect from `blink.lua`.

When creating a file, templates **🔥 fire**, **🌌 aurora**, **✨ plasma** are available — ready animations for the strip.

## The `fx` primitives

| Expression | Purpose |
|---|---|
| `fx.px(x, y, r, g, b)` / `fx.set(i, r, g, b)` | pixel colour (matrix) / LED with index i |
| `fx.px_hsv(x, y, h, s, v)` / `fx.set_hsv(i, h, s, v)` | the same by HSV (h 0..360) |
| `fx.clear(r, g, b)` | filling the whole strip |
| `fx.noise2(x, y, t)` | fast noise 0..255 — the basis of wave-like effects |
| `fx.setpal{...}`, `fx.pxg(x, y, t)`, `r, g, b = fx.grad(t)` | a palette of up to 8 colours, gradient fills |
| `fx.heat(i)` / `fx.heat_set(i, v)` | a "heat" buffer — flame simulation |
| `fx.t`, `fx.frame`, `fx.cols`, `fx.rows`, `fx.count` | ms since start, frame number, dimensions |

**Important.** A single frame is limited to ~30 ms — avoid heavy computations across all pixels. An error in a frame disables the effect; after the file is corrected and saved, the effect resumes automatically.

---
**Back:** [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples) · **Next:** [MQTT](https://github.com/avaksru/SensorHub/wiki/EN-MQTT)