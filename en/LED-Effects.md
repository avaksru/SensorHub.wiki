# Lights & effects

> [[ru/LED-Effects|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

SensorHub can drive two kinds of LEDs:

- **A plain three-colour LED** — 3 wires on the R, G, B pins (the `pwm` mode);
- **An addressable WS2812 strip (NeoPixel)** — one data wire, every LED has its own colour, up to **512 LEDs**, matrices supported (e.g. 8×8) (the `ws2812` mode).

You do not configure it in a menu — a tiny setup script `rgb_setup{...}` does it. Handy: your light configuration lives in your script.

---

## Step 1. Tell it what LEDs you have

A plain LED on pins 10, 11, 14 (R, G, B):

```lua
-- light.lua
rgb_setup{ mode='pwm', r=10, g=11, b=14, gamma=true }
```

A WS2812 strip: 10 LEDs on pin 8:

```lua
-- light.lua
rgb_setup{ mode='ws2812', pin=8, count=10, gamma=true }
```

An 8×8 matrix on pin 8 (snake layout — how strips usually wind):

```lua
rgb_setup{ mode='ws2812', pin=8, cols=8, rows=8, layout='snake', gamma=true }
```

Extra keys for the same call: `brightness=0..100`, `color='#ff8800'` (or `color={r=255,g=136,b=0}`), `effect='rainbow'` (see below), `power=true|false`, for PWM LEDs `invert=true` for common-anode wiring; for matrices — `flipx=true/flipy=true` to mirror.

💡 *Where should this script live? Create `light.lua` with `rgb_setup{...}` and add a `lua`/`SCRIPT` element with a long period (60 s) — the setup applies on the first run. Or place `rgb_setup{...}` inside the first frame ("hybrid" below).*

## Step 2. Built-in effects

| Name | What it shows |
|---|---|
| `none` | just a colour |
| `blink` | blink |
| `breathe` | a calm "breathing" |
| `rainbow` | all colours flowing |
| `chase` | a running wave |
| `fadein` / `fadeout` | one smooth on / off over the given time |

How to drive:

1. A plain colour: `rgb_set(255, 100, 0)` or `rgb_hex('#ff6400')` or `rgb_hsv(300, 0.8, 1)`
2. An effect: `rgb_effect('rainbow', 5000)` — a 5 s period
3. Smoothly light up: `rgb_effect('fadein', 2000)` (2 s from zero to full brightness)
4. Cut the power to LEDs: `rgb_power(0)`; back: `rgb_power(1)`
5. Overall brightness: `rgb_brightness(30)` (30 %)

```lua
-- light.lua: the strip blinks red, 40 % bright
rgb_setup{ mode='ws2812', pin=8, count=10, gamma=true, effect='blink', period=600 }
rgb_brightness(40)
```

## Step 3. Your own animations — `on_frame(fx)`

Add an `on_frame(fx)` function to a script file — it paints frames: `fx.px(x, y, r, g, b)` paints a pixel, `fx.clear(r, g, b)` paints the whole strip. It is called 10–30 times per second.

**A red pulse:**

```lua
function on_frame(fx)
  local v = 128 + 127 * math.sin(fx.t / 700)   -- 1..255, a smooth wave
  fx.clear(v, 0, 0)
end
```

**A rainbow across the strip (HSV):**

```lua
function on_frame(fx)
  for i = 0, fx.count - 1 do
    local hue = (fx.t / 5000 + i / fx.count) % 1 * 360
    fx.set_hsv(i, hue, 1, 1)
  end
end
```

**A hybrid** (setup + animation in one file):

```lua
function on_frame(fx)
  if fx.frame == 1 then
    rgb_setup{ mode='ws2812', pin=8, count=30, gamma=true }
  end
  fx.clear(0, 0, 255)
end
```

## Step 4. Turn an effect on

- In the "Scripts" editor open the file with `on_frame` and press **▶ Enable** — the strip lives by your script. Press again to change the effect.
- From another script: `rgb_effect('fx:blink.lua')` — the effect from `blink.lua`.

Ready templates when creating a file: **🔥 fire**, **🌌 aurora**, **✨ plasma** — press a template button and get a beautiful animation at once.

## The `fx` primitives — a cheat sheet

| Expression | Meaning |
|---|---|
| `fx.px(x, y, r, g, b)` / `fx.set(i, r, g, b)` | paint a pixel (matrices) / LED # |
| `fx.px_hsv(x, y, h, s, v)` / `fx.set_hsv(i, h, s, v)` | same by HSV (h 0..360) |
| `fx.clear(r, g, b)` | fill everything |
| `fx.noise2(x, y, t)` | fast noise 0..255 — clouds and waves come from it |
| `fx.setpal{'#000', '#fff', ...}`, `fx.pxg(x, y, t)`, `r, g, b = fx.grad(t)` | a palette up to 8 colours and gradient fills |
| `fx.heat(i)` / `fx.heat_set(i, v)` | a "heat" buffer — for flame simulations |
| `fx.t`, `fx.frame`, `fx.cols`, `fx.rows`, `fx.count` | ms since start, frame number, dimensions |

⚠️ *Every `on_frame` lives ~30 ms — do not put heavy loops over all 512 pixels with heavy math inside. A frame error turns the effect off; fix and save the file — it restarts on its own.*

➡ ⬅ [[en/Lua-Script-Examples|Back: Script examples]] · ➡ [[en/MQTT|Next: MQTT]]