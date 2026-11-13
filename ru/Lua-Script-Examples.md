# Примеры скриптов

> [[ru/Home|🇷🇺 Русский]] · [[en/Lua-Script-Examples|🇬🇧 English]]

Готовые рецепты: скопируйте текст в новый файл во вкладке «Скрипты», нажмите **Сохранить** → **Тест**. В примерах встречаются id элементов (`bme1`, `temp_living`…), номера GPIO (`4`, `6`…) и имена переключателей (`night`) — замените на свои. Азбука — на странице [[ru/Lua-Scripts|Скрипты с нуля]].

---

## 1. Средняя температура двух комнат

**Задача:** один элемент, показывающий среднюю температуру гостиной и кухни.

```lua
function on_update()
  local a = sensors.temp_living and sensors.temp_living.temperature
  local b = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not a and not b then return nil end      -- показаний нет вообще
  if not a then return b end                  -- доступен только один термометр
  if not b then return a end
  return (a + b) / 2
end
```

Как подключить: **Сенсоры → ＋ Добавить** → Драйвер `lua` / Тип `SCRIPT` → Файл: имя скрипта → ID `avg_temp`.

## 2. Сглаживание дёргающихся показаний

**Задача:** датчик скачет ±1°, хочется спокойную кривую.

```lua
-- Медленно догоняет реальное значение
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.smooth = state.smooth == nil and t or state.smooth * 0.9 + t * 0.1
  return math.floor(state.smooth * 10 + 0.5) / 10   -- округление до 0.1
end
```

💡 *`state` — память скрипта: всё, что сюда положите, доживёт до следующего запуска.*

## 3. Из ADC-пина в «проценты освещённости»

**Задача:** на GPIO 4 висит фоторезисторный модуль; показать 0–100 %.

```lua
function on_update()
  local raw = adc_read(4)          -- сырой АЦП 0..4095
  if not raw then return nil end
  return math.floor(raw / 4095 * 100)
end
```

## 4. Термостат с гистерезисом

**Задача:** включать обогрев (реле на GPIO 6), когда холоднее 18 °C, выключать при 20 °C.

```lua
local PIN = 6
local LOW, HIGH = 18, 20

function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  if not state.ready then
    gpio_mode(PIN, 'out')
    state.ready, state.on = true, false
  end
  if not state.on and t < LOW  then state.on = true end
  if state.on and t > HIGH then state.on = false end
  gpio_write(PIN, state.on and 1 or 0)
  return { heater = state.on and 1 or 0 }
end
```

💡 *Два порога вместо одного (гистерезис) — чтобы реле не «строчило» включениями возле границы.*

## 5. Свет по расписанию

**Задача:** лампа на GPIO 5 светит с 18:00 до 23:00.

```lua
local PIN = 5

function on_update()
  local d = os.date('*t')                 -- таблица времени: d.hour, d.min, d.wday
  if not d then return nil end            -- время ещё не синхронизировано
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  local lamp_on = d.hour >= 18 and d.hour < 23
  gpio_write(PIN, lamp_on and 1 or 0)
  return { lamp = lamp_on and 1 or 0 }
end
```

💡 *Часовой пояс задаётся на вкладке «Подключение». Дни недели: `d.wday`, 1 = воскресенье, «будни» = `d.wday >= 2 and d.wday <= 6`.*

## 6. Головной выключатель из панели

**Задача:** в панели есть виртуальный переключатель `night`; своим положением управляет лампа на GPIO 8.

```lua
local PIN = 8

function on_update()
  local sw = virtual_get('night')         -- SWITCH: 1 или 0
  if not sw then return nil end
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  gpio_write(PIN, (sw == 1) and 1 or 0)
  return { value = sw }
end
```

Как создать SWITCH: **Сенсоры → ＋ Добавить** → Драйвер `virtual` / Тип `SWITCH` → ID `night`, включите флажок **Сохранять состояние**.

## 7. Кнопка на пине переключает реле

**Задача:** нажатие кнопки (GPIO 7, между пином и GND) меняет состояние реле (GPIO 6).

```lua
local BUTTON, RELAY = 7, 6

function on_update()
  if not state.ready then
    gpio_mode(BUTTON, 'in_pu')            -- подтяжка к питанию: отпущена = 1
    gpio_mode(RELAY, 'out')
    gpio_write(RELAY, 0)
    state.ready = true
  end
  local pressed = gpio_read(BUTTON) == 0  -- нажата = 0
  if pressed and not state.was then
    state.on = not state.on               -- щёлкнули по нажатию
  end
  state.was = pressed
  gpio_write(RELAY, state.on and 1 or 0)
  return { value = state.on and 1 or 0 }
end
```

💡 *Период опроса такого элемента ставьте 200–300 мс, чтобы «ловить» нажатия.*

## 8. Отправка всех показаний в MQTT

**Задача:** раз в период отправлять всю телеметрию одним сообщением.

```lua
function on_update()
  if not mqtt_connected() then return nil end
  mqtt_publish('/sensorhub/all', json_encode(sensors))
  return nil
end
```

Настройка брокера и простое объяснение — [[ru/MQTT|MQTT]].

## 9. Отправка значения со временем

**Задача:** в тему `/sensorhub/kitchen/temp` отдавать строку `21.4 °C в 12:34`.

```lua
function on_update()
  if not mqtt_connected() then return nil end
  local t = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not t then return nil end
  local s = string.format('%0.1f °C в %s', t, date_str('%H:%M') or '')
  mqtt_publish('/sensorhub/kitchen/temp', s)
  return nil
end
```

## 10. «Рабочее время» для скриптов

**Задача:** отдавать `1` в будни с 09:00 до 18:00, иначе `0`.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end
  local workday = d.wday >= 2 and d.wday <= 6     -- 1 = воскресенье
  local in_hours = d.hour >= 9 and d.hour < 18
  return { work = (workday and in_hours) and 1 or 0 }
end
```

## 11. Время работы устройства (uptime)

```lua
function on_update()
  return math.floor(time_ms() / 60000)   -- мс → минуты
end
```

## 12. Суточный максимум температуры

**Задача:** показывать в виртуальном элементе `max_today`, насколько тепло было сегодня.

```lua
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.max = state.max == nil and t or math.max(state.max, t)
  virtual_set('max_today', math.floor(state.max * 10) / 10)
  return nil
end
```

💡 *Чтобы максимум «пережил» перезагрузку, у элемента `INPUT` включите **Сохранять состояние**.*

## 13. Разбор JSON-текста

**Задача:** в виртуальном элементе `json_in` лежит текст JSON; вытащить из него `value`.

```lua
function on_update()
  local t = virtual_get('json_in')       -- INPUT с текстом JSON
  if not t then return nil end
  local data = json_decode(t)            -- текст → таблица
  if type(data) == 'table' and data.value then
    return { value = tonumber(data.value) }
  end
  return nil
end
```

## Шпаргалка команд

| Команда | Что делает |
|---|---|
| `log(...)`, `print(...)` | запись в журнал (виден по кнопке **Тест**) |
| `sensors[id].attr` / `read(id)` | свежие показания любого элемента |
| `virtual_get(id)` / `virtual_set(id, v)` | читать / писать виртуальные элементы |
| `mqtt_publish(topic, s)` / `mqtt_connected()` | публикация / статус соединения |
| `gpio_mode(p, 'in'\|'in_pu'\|'in_pd'\|'out')` | настроить пин |
| `gpio_read(p)` / `gpio_write(p, 0\|1)` | читать / писать пин |
| `adc_read(p)` | сырой АЦП, 0..4095 |
| `time()`, `time_ms()` | unix-секунды / мс с загрузки |
| `date_str(fmt)`, `os.date()` | локальное время (например `'%H:%M'`) |
| `sync_time()` | перезапуск синхронизации времени |
| `json_encode(t)`, `json_decode(s)` | таблица ↔ текст JSON |
| `state`, `tick`, `self.id`, `self.script` | память / счётчик запусков / ID и файл скрипта |

➡ ⬅ [[ru/Lua-Scripts|Назад: Скрипты с нуля]] · ➡ [[ru/LED-Effects|Далее: Свет и эффекты]]