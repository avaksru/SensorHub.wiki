# Примеры Lua для LED

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-LED-Script-Examples) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-LED-Script-Examples)

Готовые скрипты для RGB-светодиодов, лент и матриц WS2812. Вставьте текст в новый файл на вкладке **Скрипты**, нажмите **Сохранить** → **Тест**. Замените номера GPIO на свои. Основы — в разделе [LED: быстрый старт](https://github.com/avaksru/SensorHub/wiki/RU-LED-Quick-Start).

---

## 1. Включить один LED и менять цвет

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "pwm", r = 10, g = 11, b = 14 }
    initialized = true
  end

  local hue = (time_ms() / 10000) % 1 * 360
  rgb_hsv(hue, 1, 1)
  return { hue = math.floor(hue) }
end
```

## 2. Плавное изменение яркости

```lua
local initialized = false
local b, up = 10, true

function on_update()
  if not initialized then
    rgb_setup{ mode = "pwm", r = 10, g = 11, b = 14 }
    rgb_set(255, 120, 40)
    initialized = true
  end

  b = up and b + 1 or b - 1
  if b >= 80 then up = false end
  if b <= 10 then up = true end
  rgb_brightness(b)
  return { brightness = b }
end
```

## 3. Лента одним цветом

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "ws2812", pin = 4, count = 30, brightness = 40, gamma = true }
    initialized = true
  end

  rgb_set(0, 150, 255)
  return { value = 1 }
end
```

## 4. Радуга на ленте

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "ws2812", pin = 4, count = 30 }
    initialized = true
  end

  rgb_effect("rainbow", { period = 5000, brightness = 40 })
  return { value = 1 }
end
```

## 5. Огонь на ленте

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "ws2812", pin = 4, count = 30, brightness = 25, gamma = true }
    initialized = true
  end

  rgb_effect("fire", { period = 2000 })
  return { value = 1 }
end
```

## 6. Северное сияние на матрице

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{
      mode = "ws2812", pin = 4,
      cols = 8, rows = 8, layout = "snake",
      brightness = 20, gamma = true
    }
    initialized = true
  end

  rgb_effect("aurora", { period = 8000, brightness = 20 })
  return { value = 1 }
end
```

## 7. Рассвет по расписанию

```lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "ws2812", pin = 4, count = 30 }
    initialized = true
  end

  local d = os.date('*t')
  if not d then return nil end

  if d.hour == 7 and d.min == 0 and d.sec < 10 then
    rgb_effect("sunrise", { duration = 60000, brightness = 50 })
  end

  return { value = 1 }
end
```

## 8. Лестничный эффект по переключателю

Создайте виртуальный переключатель `LED-stairs`.

```lua
local initialized = false
local lastState = nil

function on_update()
  local state = virtual_get("LED-stairs")
  if state ~= 0 and state ~= 1 then
    error("Создайте виртуальный переключатель LED-stairs")
  end

  if not initialized then
    rgb_setup{ mode = "ws2812", pin = 4, count = 60, brightness = 30, gamma = true }
    initialized = true
  end

  if state ~= lastState then
    if state == 1 then
      rgb_effect("stairs_on", { duration = 4000, steps = 12, color = "#ffcc88" })
    else
      rgb_effect("stairs_off", { duration = 4000, steps = 12, reverse = true })
    end
    lastState = state
  end

  return { value = state }
end
```

## 9. Управление эффектами с панели через SWITCH

Создайте виртуальный переключатель `LED-on`.

```lua
local initialized = false
local lastState, bright, count = nil, 20, 0

function on_update()
  local state = virtual_get("LED-on")
  if state ~= 0 and state ~= 1 then
    error("Создайте виртуальный переключатель LED-on")
  end

  if not initialized then
    rgb_setup{
      mode = "ws2812", pin = 4,
      cols = 8, rows = 8, layout = "snake",
      brightness = 20, gamma = true
    }
    initialized = true
  end

  if state ~= lastState then
    if state == 1 then
      count = 0; bright = 20
      rgb_effect("rainbow_waves", { period = 4000, brightness = 20 })
    else
      rgb_effect("fadeout", { duration = 5000 })
    end
    lastState = state
  end

  if state == 1 then
    count = count + 1
    bright = count <= 15 and bright + 2 or bright - 2
    if count == 30 then count = 0 end
    rgb_brightness(bright)
  end

  return { value = state }
end
```

## 10. Проверка матрицы 8×8

```lua
local started = false
local colors = {
  {255, 0, 0}, {0, 255, 0}, {0, 0, 255}, {255, 255, 255}
}

function on_update()
  if not started then
    rgb_setup{
      mode = "ws2812", pin = 4,
      cols = 8, rows = 8, layout = "snake",
      brightness = 10, power = true
    }
    rgb_effect("fx:matrix_test", 0)
    started = true
  end
  return { value = 1 }
end

function on_frame(fx)
  local cycle = 4 * 1000 + fx.count * 150
  local t = fx.t % cycle
  if t < 4000 then
    local c = colors[math.floor(t / 1000) + 1]
    fx.clear(c[1], c[2], c[3])
  else
    fx.clear(0, 0, 0)
    fx.set(math.floor((t - 4000) / 150), 255, 255, 255)
  end
end
```

---

## Справочник команд LED

| Команда | Назначение |
|---|---|
| `rgb_setup{...}` | Настройка LED, ленты или матрицы |
| `rgb_set(r, g, b)` | Цвет в RGB 0–255 |
| `rgb_hex("#rrggbb")` | Цвет в HEX |
| `rgb_hsv(h, s, v)` | Цвет в HSV |
| `rgb_brightness(0..100)` | Общая яркость |
| `rgb_power(true/false)` | Включить / выключить |
| `rgb_effect(name, opts)` | Запустить встроенный эффект |
| `fx.clear(r, g, b)` | Залить всё одним цветом (в `on_frame`) |
| `fx.set(i, r, g, b)` | Задать цвет светодиода `i` |
| `fx.px(x, y, r, g, b)` | Задать цвет пикселя матрицы |

---
**Назад:** [LED: быстрый старт](https://github.com/avaksru/SensorHub/wiki/RU-LED-Quick-Start) · **Далее:** [Свет и эффекты](https://github.com/avaksru/SensorHub/wiki/RU-LED-Effects)