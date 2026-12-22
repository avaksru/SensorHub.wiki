# LED: быстрый старт

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-LED-Quick-Start) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-LED-Quick-Start)

SensorHub умеет управлять двумя типами светодиодов:

- **Обычный RGB-светодиод** — три вывода R, G, B и общий GND. Подключается к трём GPIO и управляется ШИМ.
- **Адресная лента или матрица WS2812** (NeoPixel) — один провод данных, до **512 светодиодов**.

Все примеры используют вкладку **Скрипты**: создайте файл `led.lua`, сохраните и назначьте его элементу с драйвером `lua` / `SCRIPT`.

---

## 1. Включить один обычный светодиод

Подключите R, G, B к GPIO 10, 11, 14, общий вывод — к GND.

```lua
-- led.lua
local initialized = false

function on_update()
  if not initialized then
    rgb_setup{ mode = "pwm", r = 10, g = 11, b = 14, brightness = 50 }
    initialized = true
  end

  rgb_set(255, 255, 255)   -- белый свет
  return { value = 1 }
end
```

- `rgb_setup{...}` — настройка выводов и общей яркости.
- `rgb_set(r, g, b)` — цвет, каждый канал 0–255.
- `rgb_power(false)` — полностью выключить свет.

---

## 2. Менять цвет, яркость и теплоту

### Яркость

```lua
rgb_brightness(30)   -- 30 %
```

### Цвет

```lua
rgb_set(255, 0, 0)            -- красный
rgb_hex("#ffcc88")            -- тёплый свет
rgb_hsv(120, 1, 1)            -- зелёный
rgb_hsv(30, 0.8, 1)           -- тёплый оранжевый
```

### Тёплый и холодный белый

```lua
rgb_set(255, 180, 80)   -- тёплый белый
rgb_set(200, 220, 255)  -- холодный белый
rgb_hsv(40, 0.3, 1)     -- тёплый через HSV
rgb_hsv(220, 0.2, 1)    -- холодный через HSV
```

---

## 3. Использовать встроенные эффекты

### Простые эффекты

| Эффект | Описание |
|---|---|
| `none` | Статический цвет |
| `blink` | Мигание |
| `breathe` | «Дыхание» яркостью |
| `rainbow` | Перелив цветов |
| `chase` | Бегущая волна |
| `fadein` / `fadeout` | Плавное вкл./выкл. |

```lua
rgb_setup{ mode = "ws2812", pin = 4, count = 10 }
rgb_effect("rainbow", { period = 3000, brightness = 30 })
```

### Эффекты для лент и матриц

| Эффект | Описание |
|---|---|
| `sunrise` | Рассвет |
| `sunset` | Закат |
| `stairs_on` / `stairs_off` | Ступени |
| `aurora` | Северное сияние |
| `fire` | Пламя |
| `lava` | Лава |
| `waterfall` | Водопад |
| `ripple` | Рябь |
| `wave_2d` | Волны |
| `rainbow_waves` | Радужные волны |

```lua
rgb_setup{
  mode = "ws2812", pin = 4,
  cols = 8, rows = 8, layout = "snake",
  brightness = 20, gamma = true
}
rgb_effect("fire", { period = 2000, brightness = 25 })
```

### Остановка

```lua
rgb_effect("none")      -- остановить анимацию
rgb_power(false)        -- выключить свет
rgb_power(true)         -- включить обратно
```

---

## 4. Параметры эффектов

```lua
rgb_effect("aurora", {
  period = 8000,        -- скорость, мс
  brightness = 30,      -- яркость 0–100 %
  gamma = true          -- гамма-коррекция
})
```

| Параметр | Назначение |
|---|---|
| `period` / `duration` | Время в мс |
| `frequency` | Частота в Гц |
| `brightness` | Яркость 0–100 % |
| `gamma` | Гамма-коррекция |
| `color` | Базовый цвет (`"#ffcc88"` или `{255,204,136}`) |
| `steps` | Число ступеней |
| `reverse` | Обратное направление |

Для одноразовых эффектов (`sunrise`, `sunset`, `stairs_*`, `fadein`, `fadeout`) используйте `duration`. Для зацикленных — `period`.

---

## 5. Автозапуск после перезагрузки

1. Сохраните скрипт в **Скрипты**.
2. На вкладке **Сенсоры** добавьте элемент: Драйвер `lua`, Тип `SCRIPT`, файл `led.lua`, период `1000` мс.
3. Флаг `initialized` защитит от повторного вызова `rgb_setup`.

---

## 6. Проверка матрицы 8×8

Сохраните пример [matrix_test.lua](https://github.com/avaksru/SensorHub/blob/main/docs/scripts/matrix_test.lua) и нажмите **Тест**. Матрица поочерёдно зажжётся красным, зелёным, синим, белым — это проверка подключения и раскладки.

---

Готовые примеры и анимации: [Примеры Lua для LED](https://github.com/avaksru/SensorHub/wiki/RU-LED-Script-Examples).  
Полный справочник: [Свет и эффекты](https://github.com/avaksru/SensorHub/wiki/RU-LED-Effects).

---
**Назад:** [Скрипты: основы](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Scripts) · **Далее:** [Примеры Lua для LED](https://github.com/avaksru/SensorHub/wiki/RU-LED-Script-Examples)