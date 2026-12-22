# Примеры скриптов

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Script-Examples) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples)

Готовые решения: вставьте текст в новый файл на вкладке «Скрипты», нажмите **Сохранить** → **Тест**. В примерах используются идентификаторы элементов (`bme1`, `temp_living`), номера GPIO (`4`, `6`) и имена переключателей (`night`) — их следует заменить на свои значения. Основные сведения приведены на странице [Скрипты: основы](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Scripts).

---

## 1. Средняя температура двух комнат

**Задача.** Один элемент, отображающий среднее значение температуры гостиной и кухни.

```lua
function on_update()
  local a = sensors.temp_living and sensors.temp_living.temperature
  local b = sensors.temp_kitchen and sensors.temp_kitchen.temperature
  if not a and not b then return nil end      -- показания отсутствуют
  if not a then return b end                  -- доступен один термометр
  if not b then return a end
  return (a + b) / 2
end
```

Подключение: **Сенсоры → ＋ Добавить** → Драйвер `lua` / Тип `SCRIPT` → Файл: имя сценария → ID `avg_temp`.

## 2. Сглаживание показаний

**Задача.** Датчик даёт нестабильные значения; требуется плавная кривая.

```lua
-- Постепенное приближение к актуальному значению
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.smooth = state.smooth == nil and t or state.smooth * 0.9 + t * 0.1
  return math.floor(state.smooth * 10 + 0.5) / 10   -- округление до 0.1
end
```

**Примечание.** Таблица `state` сохраняет значения между вызовами — это хранилище сценария.

## 3. Пересчёт значения АЦП в проценты

**Задача.** Модуль фоторезистора подключён к GPIO 4; требуется отображение 0–100 %.

```lua
function on_update()
  local raw = adc_read(4)          -- исходное значение АЦП 0..4095
  if not raw then return nil end
  return math.floor(raw / 4095 * 100)
end
```

## 4. Термостат с гистерезисом

**Задача.** Включение обогрева (реле на GPIO 6) при температуре ниже 18 °C и отключение при 20 °C.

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

**Примечание.** Два порога вместо одного исключают многократные переключения реле вблизи границы включения.

## 5. Управление освещением по расписанию

**Задача.** Лампа на GPIO 5 включается ежедневно с 18:00 до 23:00.

```lua
local PIN = 5

function on_update()
  local d = os.date('*t')                 -- таблица времени: d.hour, d.min, d.wday
  if not d then return nil end            -- время не синхронизировано
  if not state.ready then state.ready = true; gpio_mode(PIN, 'out') end
  local lamp_on = d.hour >= 18 and d.hour < 23
  gpio_write(PIN, lamp_on and 1 or 0)
  return { lamp = lamp_on and 1 or 0 }
end
```

**Примечание.** Часовой пояс задаётся на вкладке «Подключение». Дни недели: `d.wday`, значение 1 — воскресенье; будни — `d.wday >= 2 and d.wday <= 6`.

## 6. Переключатель из панели

**Задача.** Виртуальный переключатель `night` панели управляет лампой на GPIO 8.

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

Создание SWITCH: **Сенсоры → ＋ Добавить** → Драйвер `virtual` / Тип `SWITCH` → ID `night`; включите флажок **Сохранять состояние**.

## 7. Кнопка управляет реле

**Задача.** Нажатие кнопки (GPIO 7, между выводом и GND) изменяет состояние реле (GPIO 6).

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
    state.on = not state.on               -- переключение по нажатию
  end
  state.was = pressed
  gpio_write(RELAY, state.on and 1 or 0)
  return { value = state.on and 1 or 0 }
end
```

**Рекомендация.** Для подобного элемента задайте период опроса 200–300 мс, чтобы своевременно регистрировать нажатия.

## 8. Публикация по MQTT с контролем округления

**Задача.** Отправлять показания в формате JSON с фиксированным числом знаков.

**Важно.** Показания хранятся как числа float32 — `json_encode` печатает их с «хвостом» вида `21.40000095`. Округление работает только через `string.format`: спецификация `%.2f` печатает ровно два знака, и хвост не попадает в сообщение.

```lua
-- Округление до 2 знаков: значения без «хвоста» float32
local function f2(v)
  return v and string.format('%.2f', v) or 'null'
end

function on_update()
  local ms = time_ms()
  local d = read('scd1') or {}           -- показания элемента SCD41
  if mqtt_connected() then
    -- JSON собираем сами: %.2f печатает ровно 2 знака, хвост float32 не попадает
    local payload = string.format(
      '{"temperature":%s,"humidity":%s,"co2":%d,"uptime_s":%d%s}',
      f2(d.temperature),
      f2(d.humidity),
      d.co2 or 0,
      math.floor(ms / 1000),
      date_str() and string.format(',"stamp":"%s"', date_str()) or ''
    )
    mqtt_publish('sensorhub/' .. self.id, payload)
  else
    log('MQTT не подключен — публикация пропущена')
  end
  return nil
end
```

**Примечание.** Если контроль разрядности не нужен, допустим простой вариант — `mqtt_publish('sensorhub/all', json_encode(sensors))`. Темы и префикс описаны на странице [MQTT](https://github.com/avaksru/SensorHub/wiki/RU-MQTT).

## 9. Публикация значения с отметкой времени

**Задача.** В тему `/sensorhub/kitchen/temp` передавать строку вида `21.4 °C в 12:34`.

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

## 10. Признак рабочего времени

**Задача.** Возвращать `1` в будние дни с 09:00 до 18:00, иначе `0`.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end
  local workday = d.wday >= 2 and d.wday <= 6     -- 1 = воскресенье
  local in_hours = d.hour >= 9 and d.hour < 18
  return { work = (workday and in_hours) and 1 or 0 }
end
```

## 11. Время работы устройства (uptime, формат «1d HH:MM»)

**Задача.** Отображать время работы устройства в виде дней и часов («1d 05:23»). Показания элемента-сценария всегда числа, поэтому текстовая строка записывается в виртуальный элемент `INPUT`, а в карточку возвращается числовое значение.

```lua
-- Виртуальный элемент INPUT с ID uptime_text хранит строку вида «1d 05:23»
function on_update()
  local total_min = math.floor(time_ms() / 60000)
  local days = math.floor(total_min / 1440)
  local h = math.floor((total_min % 1440) / 60)
  local m = total_min % 60
  virtual_set('uptime_text', string.format('%dd %02d:%02d', days, h, m))
  return { minutes = total_min }
end
```

**Подключение.** Создайте два элемента: карточку-сценарий (Драйвер `lua` / `SCRIPT`, Файл: имя сценария, ID `uptime`) и виртуальный элемент `INPUT` с ID `uptime_text` — строка «1d 05:23» появится на его карточке.

## 12. Суточный максимум температуры

**Задача.** Отображать в виртуальном элементе `max_today` максимальное значение температуры за период.

```lua
function on_update()
  local t = sensors.bme1.temperature
  if not t then return nil end
  state.max = state.max == nil and t or math.max(state.max, t)
  virtual_set('max_today', math.floor(state.max * 10) / 10)
  return nil
end
```

**Примечание.** Для сохранения значения после перезагрузки включите параметр **Сохранять состояние** у элемента `INPUT`.

## 13. Разбор строки JSON

**Задача.** В виртуальном элементе `json_in` записана строка JSON; требуется извлечь поле `value`.

```lua
function on_update()
  local t = virtual_get('json_in')       -- INPUT со строкой JSON
  if not t then return nil end
  local data = json_decode(t)            -- строка → таблица
  if type(data) == 'table' and data.value then
    return { value = tonumber(data.value) }
  end
  return nil
end
```

## 14. Управление виртуальным термостатом

**Задача.** Включить термостат `floor_thermo` с целевой температурой 22 °C и гистерезисом 0.5 °C, а ночью — понизить цель до 18 °C.

```lua
function on_update()
  local d = os.date('*t')
  if not d then return nil end

  if d.hour >= 23 or d.hour < 6 then
    thermostat_set("floor_thermo", true, 18.0, 0.5)
  else
    thermostat_set("floor_thermo", true, 22.0, 0.5)
  end

  return nil
end
```

**Примечание.** `thermostat_set(id, running, target, hysteresis)` — функция для управления виртуальным термостатом. Параметры `running`, `target`, `hysteresis` необязательны; `nil` оставляет прежнее значение. Подробная инструкция по созданию и настройке термостата — на странице [Виртуальный термостат](https://github.com/avaksru/SensorHub/wiki/RU-Thermostat).

## 15. Текущее значение, минимум, максимум и среднее по часам за сутки

**Задача.** Для датчика температуры `temp_living` вернуть:

- текущее значение;
- минимум и максимум за последние 24 часа;
- среднее значение за каждый час из последних 24 часов.

Если устройство работает меньше суток, минимум/максимум и средние считаются за тот период, за который данные уже есть.

```lua
local SENSOR_ID = "temp_living"
local ATTR = "temperature"
local HOURS = 24
local SAMPLES_PER_HOUR = 60 -- условно одно значение в минуту; подстройте под период опроса
local MAX_SAMPLES = HOURS * SAMPLES_PER_HOUR

function on_update()
  local v = sensors[SENSOR_ID] and sensors[SENSOR_ID][ATTR]
  if type(v) ~= "number" then return nil end

  -- state.history — кольцевой буфер значений: { { t_ms, value }, ... }
  state.history = state.history or {}
  local now = time_ms()
  local history = state.history

  -- удаляем значения старше 24 часов
  local cutoff = now - HOURS * 3600 * 1000
  local first = 1
  while first <= #history and history[first][1] < cutoff do
    first = first + 1
  end
  if first > 1 then
    for i = first, #history do
      history[i - first + 1] = history[i]
    end
    for i = #history - first + 2, #history do
      history[i] = nil
    end
  end

  -- добавляем текущее значение
  table.insert(history, { now, v })
  -- ограничиваем размер на всякий случай
  while #history > MAX_SAMPLES do
    table.remove(history, 1)
  end

  -- min / max за доступный период
  local minV, maxV = v, v
  for i = 1, #history do
    local val = history[i][2]
    if val < minV then minV = val end
    if val > maxV then maxV = val end
  end

  -- среднее по часам за последние 24 часа (или меньше, если данных меньше)
  local hourly = {}
  local hour_now = math.floor(now / (3600 * 1000))
  for offset = 0, HOURS - 1 do
    local hour = hour_now - offset
    local sum, count = 0, 0
    for i = 1, #history do
      local h = math.floor(history[i][1] / (3600 * 1000))
      if h == hour then
        sum = sum + history[i][2]
        count = count + 1
      end
    end
    if count > 0 then
      hourly[HOURS - offset] = sum / count
    else
      hourly[HOURS - offset] = nil
    end
  end

  -- округляем для наглядности
  local function f1(x) return math.floor(x * 10 + 0.5) / 10 end

  return {
    current = f1(v),
    min_24h = f1(minV),
    max_24h = f1(maxV),
    avg_h_1 = hourly[1] and f1(hourly[1]) or nil,
    avg_h_2 = hourly[2] and f1(hourly[2]) or nil,
    avg_h_3 = hourly[3] and f1(hourly[3]) or nil,
    avg_h_4 = hourly[4] and f1(hourly[4]) or nil,
    avg_h_5 = hourly[5] and f1(hourly[5]) or nil,
    avg_h_6 = hourly[6] and f1(hourly[6]) or nil,
    avg_h_7 = hourly[7] and f1(hourly[7]) or nil,
    avg_h_8 = hourly[8] and f1(hourly[8]) or nil,
    avg_h_9 = hourly[9] and f1(hourly[9]) or nil,
    avg_h_10 = hourly[10] and f1(hourly[10]) or nil,
    avg_h_11 = hourly[11] and f1(hourly[11]) or nil,
    avg_h_12 = hourly[12] and f1(hourly[12]) or nil,
    avg_h_13 = hourly[13] and f1(hourly[13]) or nil,
    avg_h_14 = hourly[14] and f1(hourly[14]) or nil,
    avg_h_15 = hourly[15] and f1(hourly[15]) or nil,
    avg_h_16 = hourly[16] and f1(hourly[16]) or nil,
    avg_h_17 = hourly[17] and f1(hourly[17]) or nil,
    avg_h_18 = hourly[18] and f1(hourly[18]) or nil,
    avg_h_19 = hourly[19] and f1(hourly[19]) or nil,
    avg_h_20 = hourly[20] and f1(hourly[20]) or nil,
    avg_h_21 = hourly[21] and f1(hourly[21]) or nil,
    avg_h_22 = hourly[22] and f1(hourly[22]) or nil,
    avg_h_23 = hourly[23] and f1(hourly[23]) or nil,
    avg_h_24 = hourly[24] and f1(hourly[24]) or nil
  }
end
```

**Как это работает.**

- `state.history` хранит пары `{time_ms(), value}` — кольцевой буфер за последние 24 часа.
- При каждом вызове `on_update` старые значения (старше 24 часов) удаляются, текущее добавляется.
- `minV`/`maxV` пересчитываются по всему буферу, поэтому даже если устройство работает меньше суток, они отражают минимум/максимум за доступный период.
- Среднее по часам считается по номеру часа от начала эпохи (`time_ms() / 3600000`). Для каждого из 24 прошедших часов, в котором есть данные, возвращается среднее; для пустых часов — `nil`.
- Значения `avg_h_1` … `avg_h_24` — от старого к новому: `avg_h_1` — час 24 назад, `avg_h_24` — текущий час.

**Подстройка.**

- `SAMPLES_PER_HOUR` не влияет на точность, а только на лимит `MAX_SAMPLES` (страховка от разрастания памяти). Можно увеличить, если период опроса очень короткий.
- Для более компактного хранения можно усреднять значения внутри часа прямо в буфере, но тогда теряется возможность пересчитывать минимум/максимум за последние сутки.
- Если нужно сохранять историю после перезагрузки, включите параметр **Сохранять состояние** у элемента `lua/SCRIPT`. Однако таблицы в `state` не сериализуются автоматически; для долговременного хранения используйте виртуальный `INPUT` с JSON через `json_encode`/`json_decode`.

## 16. Подписка на MQTT с контролем валидности данных

**Задача.** Получать влажность с другого SensorHub по MQTT, отслеживать время последнего приёма и помечать показание недействительным, если данные не обновлялись дольше заданного таймаута.

```lua
local timeout_ms = 20000

local ok, err = mqtt_subscribe("/SensorHUB/fd/custom/6055F9F6F754")
if not ok then
  log("Ошибка MQTT-подписки: " .. tostring(err))
end

function on_mqtt_message(topic, payload, data)
  local humidity = data and data.SCD40x and data.SCD40x.humidity
  if type(humidity) == "number" then
    state.humidity = humidity
    state.humidity_received_at = time_ms()
  end
end

function on_update()
  local received_at = state.humidity_received_at or 0
  local lastT = (time_ms() - received_at) / 1000
  if received_at ~= nil and time_ms() - received_at <= timeout_ms then
    return { humidity = state.humidity, valid = 1, last = lastT }
  end

  state.humidity = nil
  return { valid = 0, last = lastT }
end
```

**Как это работает.**

- `mqtt_subscribe` выполняется при загрузке скрипта. Тема в примере — полный JSON-телеметрии другого SensorHub; замените `6055F9F6F754` на MAC-адрес своего устройства или используйте wildcard.
- `on_mqtt_message` вызывается при каждом входящем сообщении. `payload` — сырая строка, `data` — таблица, если payload разобрался как JSON. Проверка `type(humidity) == "number"` гарантирует, что в переменную попало именно число, а не `null`/строка/отсутствующее поле.
- `time_ms()` — монотонное время с запуска устройства в миллисекундах. Записывая его в `state`, мы всегда знаем, когда пришли последние корректные данные.
- `on_update` возвращает `humidity` только пока данные свежие. После таймаута возвращается `valid = 0`, а `last` показывает, сколько секунд назад приходило последнее корректное сообщение. Это удобно видеть в карточке элемента и использовать в автоматизациях.

**Примечание.** `mqtt_subscribe` поддерживает wildcard `+` и `#`. Входящие сообщения ставятся в очередь; при переполнении старые отбрасываются. Подробнее про MQTT-подписки — на странице [MQTT](https://github.com/avaksru/SensorHub/wiki/RU-MQTT).

## 17. HTTP GET-запрос к внешнему API

**Задача.** Запросить удалённый ресурс и вернуть один из полученных параметров.

```lua
local URL = "https://httpbin.org/get"

function on_update()
  if not wifi_connected() then
    return { value = -1, error = "no WiFi" }
  end

  -- opts: timeout_ms (мс), max_size (байт)
  local body, code, err = http_get(URL, { timeout_ms = 10000, max_size = 4096 })
  if not body then
    log("GET failed: " .. tostring(err))
    return { value = -1, error = tostring(err) }
  end

  log("HTTP code: " .. tostring(code))
  local data = json_decode(body)
  if data and data.url then
    return { value = code, url = data.url }
  end

  return { value = code }
end
```

**Примечание.** `http_get` выполняется синхронно внутри `on_update`. При успехе возвращает `body, code, err`; если запрос не удался, `body` — `nil`, а в `err` — описание ошибки.

## 18. HTTP POST-запрос к внешнему API

**Задача.** Отправить JSON-пакет на удалённый сервер.

```lua
local URL = "https://httpbin.org/post"

function on_update()
  if not wifi_connected() then
    return { value = -1, error = "no WiFi" }
  end

  local payload = json_encode({
    sensor = self.id,
    temperature = sensors.bme1 and sensors.bme1.temperature
  })

  local body, code, err = http_post(URL, payload, { timeout_ms = 10000, max_size = 4096 })
  if not body then
    log("POST failed: " .. tostring(err))
    return { value = -1, error = tostring(err) .. " (" .. tostring(code) .. ")" }
  end

  return { value = code }
end
```

**Примечание.** Вторым аргументом `http_post` передаётся тело запроса (строка). Если нужно отправить данные формы, соберите строку самостоятельно, например `"temp=" .. tostring(t)`.

## 19. Прогноз погоды через wttr.in

**Задача.** Получить текущую погоду и краткий прогноз на завтра с сервиса `wttr.in` и показать их на карточке элемента.

```lua
-- wttr_weather.lua
local CITY = "Москва"
local URL = "https://wttr.in/" .. url_encode(CITY) .. "?format=j2"

function on_update()
  if not wifi_connected() then
    return { value = -1, error = "no WiFi" }
  end

  local body, code, err = http_get(URL, { timeout_ms = 10000, max_size = 8192 })
  if not body then
    log("http_get failed: " .. tostring(err))
    return { value = -1, error = tostring(err) }
  end

  local data = json_decode(body)
  if not data or not data.current_condition or not data.current_condition[1] then
    return { value = -1, error = "bad json" }
  end

  local cur = data.current_condition[1]
  local day = (data.weather and data.weather[1]) or {}

  -- helpers
  local function s(v) if v == nil then return "" end return tostring(v) end
  local function n(v) return tonumber(v) end
  local function arr1(t) return t and t[1] and t[1].value or "" end

  -- === Прогноз на завтра ===
  local tomorrow = (data.weather and data.weather[2]) or {}
  local t_avg    = n(tomorrow.avgtempC)

  -- Влажность на завтра: среднее по hourly[]
  local t_hum = nil
  if tomorrow.hourly then
    local sum, cnt = 0, 0
    for _, h in ipairs(tomorrow.hourly) do
      local hv = n(h.humidity)
      if hv ~= nil then
        sum = sum + hv
        cnt = cnt + 1
      end
    end
    if cnt > 0 then
      t_hum = math.floor(sum / cnt + 0.5)
    end
  end

  -- === Сегодняшний диапазон температур ===
  local today_min = n(day.mintempC)
  local today_max = n(day.maxtempC)
  local today_range = ""
  if today_min ~= nil and today_max ~= nil then
    today_range = s(today_min) .. "…" .. s(today_max) .. " °C"
  end

  -- Возвращаем 12 показателей с понятными русскими названиями
  return {
    -- текущие условия
    ["Температура"]       = n(cur.temp_C),
    ["Ощущается"]         = n(cur.FeelsLikeC),
    ["Погода"]            = arr1(cur.weatherDesc),
    ["Влажность"]         = n(cur.humidity),
    ["Ветер"]             = s(cur.winddir16Point) .. " " .. s(cur.windspeedKmph) .. " км/ч",
    ["Давление"]          = n(cur.pressure) and math.floor(n(cur.pressure) * 0.75006 + 0.5) or nil,
    ["Видимость"]         = n(cur.visibility),
    ["Облачность"]        = n(cur.cloudcover),
    ["Осадки"]            = n(cur.precipMM),
    ["Диапазон"]          = today_range,   -- сегодняшний суточный диапазон
    -- прогнозы
    ["ЗавтраТемпература"] = t_avg,          -- завтра средняя
    ["ЗавтраВлажность"]   = t_hum           -- завтра влажность
  }
end
```

**Как это работает.**

- `url_encode(CITY)` кодирует название города для URL; `?format=j2` возвращает JSON от `wttr.in`.
- Ответ разбирается через `json_decode`; текущие условия берутся из `current_condition[1]`.
- Давление переводится из гПа в мм рт. ст. умножением на `0.75006`.
- В таблице возвращаемых значений используются русские ключи — они станут именами показателей на карточке элемента.

**Подключение.** Создайте элемент: **Драйвер** `lua`, **Тип** `SCRIPT`, **Файл скрипта** `wttr_weather.lua`. Период опроса 10–15 минут будет достаточным: сервис не требует ежесекундных обращений.

## Справочник команд

| Команда | Назначение |
|---|---|
| `log(...)`, `print(...)` | запись в журнал (отображается по кнопке **Тест**) |
| `sensors[id].attr` / `read(id)` | актуальные показания любого элемента |
| `virtual_get(id)` / `virtual_set(id, v)` | чтение / запись виртуальных элементов |
| `thermostat_set(id, running, target, hysteresis)` | изменение runtime-параметров виртуального термостата (гистерезис) |
| `weather_thermostat_set(id, running, target, hysteresis, curve, factor)` | изменение runtime-параметров погодозависимого термостата |
| `pid_set(id, running, setpoint, kp, ki, kd, tuner, tuner_type)` | изменение runtime-параметров ПИД-термостата (THERMOSTAT_PID); `tuner_type` — `0` (PIDtuner) или `1` (PIDtuner2) |
| `mqtt_publish(topic, s)` / `mqtt_connected()` | публикация / статус соединения |
| `mqtt_subscribe(topic)` / `on_mqtt_message(topic, payload, data)` | подписка на MQTT / обработка входящего сообщения |
| `http_get(url, opts?)` / `http_post(url, body, opts?)` | синхронный HTTP-запрос; возвращает `body, code, err`. Опции: `timeout_ms` (1000–60000), `max_size` (256–65536), `follow_redirects` (true/false), `max_redirects` (0–20), `headers` (таблица заголовков) |
| `wifi_connected()` | статус подключения к Wi-Fi |
| `url_encode(s)` | URL-кодирование строки |
| `gpio_mode(p, 'in'\|'in_pu'\|'in_pd'\|'out')` | настройка вывода |
| `gpio_read(p)` / `gpio_write(p, 0\|1)` | чтение / запись вывода |
| `adc_read(p)` | исходное значение АЦП, 0..4095 |
| `time()`, `time_ms()` | время UNIX в секундах / мс с запуска |
| `date_str(fmt)`, `os.date()` | локальное время (например `'%H:%M'`) |
| `sync_time()` | перезапуск синхронизации времени |
| `json_encode(t)`, `json_decode(s)` | таблица ↔ строка JSON (без округления; фиксированная разрядность — `string.format`, пример № 8) |
| `state`, `tick`, `self.id`, `self.script` | хранилище / счётчик запусков / идентификатор и файл сценария |

---
**Назад:** [Скрипты: основы](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Scripts) · **Далее:** [Свет и эффекты](https://github.com/avaksru/SensorHub/wiki/RU-LED-Effects)
