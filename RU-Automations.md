# Автоматизации

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Automations) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Automations)

Механизм **локальных автоматизаций** (компонент `local_automation`) позволяет устройству reagir на события без участия внешнего сервера: включать реле по температуре, управлять освещением по расписанию, публиковать сообщения в MQTT, запускать Lua-скрипты и т.д. Все автоматизации хранятся в устройстве в файле `/littlefs/automation.json` и настраиваются через веб-интерфейс или HTTP API.

## Структура автоматизации

Каждая автоматизация — это JSON-объект со следующими разделами:

| Поле | Тип | Назначение |
|---|---|---|
| `uuid` | строка | Уникальный идентификатор (генерируется автоматически) |
| `name` | строка | Название (отображается в интерфейсе) |
| `note` | строка | Примечание / описание |
| `active` | булево | Вкл./выкл. автоматизации (по умолчанию `true`) |
| `log` | булево | Вести журнал срабатываний (по умолчанию `false`) |
| `debounce` | число | Минимальная пауза между срабатываниями, мс (по умолчанию `0`) |
| `mode` | строка | `single` (по умолчанию), `restart`, `queued`, `parallel` |
| `triggers` | массив | Список триггеров, запускающих автоматизацию |
| `conditions` | массив | Список условий, которые должны выполняться |
| `actions` | массив | Список действий, выполняемых при срабатывании |

### Режимы выполнения (`mode`)

| Режим | Назначение |
|---|---|
| `single` | Если автоматизация уже выполняется, новые срабатывания игнорируются |
| `restart` | При новом срабатывании текущее выполнение прерывается и начинается заново |
| `queued` | Срабатывания ставятся в очередь и выполняются по порядку |
| `parallel` | Каждое срабатывание выполняется независимо |

## Триггеры (когда запускается)

Каждый триггер содержит поля `type`, `active`, и типовые поля в зависимости от вида.

| Тип | Поля | Назначение |
|---|---|---|
| `property` | `endpoint`, `property`, `statement` | Изменение показания датчика/элемента |
| `mqtt` | `topic`, `statement` | Получение сообщения в MQTT-тему |
| `state` | `state`, `statement` | Изменение внутреннего состояния автоматизации |
| `time` | `time` | Срабатывание в заданное время (ЧЧ:ММ) |
| `interval` | `interval`, `intervalUnit` | Периодически (секунды или минуты) |
| `startup` | — | При запуске устройства |

Пример триггера «температура выше 25 °C»:

```json
{
  "type": "property",
  "endpoint": "SensorHub/bme1",
  "property": "temperature",
  "above": 25,
  "name": "Жара"
}
```

Пример триггера «каждую минуту»:

```json
{
  "type": "interval",
  "interval": 60,
  "intervalUnit": "seconds",
  "name": "Каждую минуту"
}
```

Пример триггера «в 18:00»:

```json
{
  "type": "time",
  "time": "18:00",
  "name": "Вечер"
}
```

Пример триггера «MQTT-сообщение в тему»:

```json
{
  "type": "mqtt",
  "topic": "home/bedroom/motion",
  "equals": "ON",
  "name": "Движение"
}
```

### Утверждение триггера (`statement`)
Для триггеров `property`, `mqtt`, `state` указывается условие срабатывания:

| Ключ | Назначение | Пример значения |
|---|---|---|
| `equals` | Значение равно указанному | `{ "equals": 25 }` |
| `differs` | Значение отличается от указанного | `{ "differs": 0 }` |
| `above` | Значение ≥ указанному | `{ "above": 20 }` |
| `below` | Значение ≤ указанному | `{ "below": 5 }` |
| `between` | Значение в диапазоне (строка «min,max») | `{ "between": "18,24" }` |
| `outside` | Значение вне диапазона (строка «min,max») | `{ "outside": "10,30" }` |
| `changes` | Значение изменилось на величину | `{ "changes": 2 }` |
| `updates` | Любое изменение значения | `{ "updates": 1 }` |

## Условия (фильтр перед действием)

Условия проверяются после срабатывания триггера. Если условия не выполнены — действия не запускаются.

| Тип | Поля | Назначение |
|---|---|---|
| `property` | `endpoint`, `property`, `statement` | Показание элемента удовлетворяет условию |
| `mqtt` | `topic`, `property`, `statement` | Поле JSON-сообщения MQTT удовлетворяет условию |
| `state` | `state`, `statement` | Внутреннее состояние удовлетворяет условию |
| `date` | `statement` | День месяца (строка «ДД» или «ДД.ММ») |
| `time` | `statement` | Время суток (строка «ЧЧ:ММ») |
| `week` | `days` | Дни недели (массив чисел, 1=воскресенье … 7=суббота) |
| `pattern` | `pattern`, `statement` | Шаблон с подстановками `{{...}}` |
| `AND` | `conditions` (массив) | Все вложенные условия должны быть верны |
| `OR` | `conditions` (массив) | Хотя бы одно вложенное условие верно |
| `NOT` | `conditions` (массив) | Ни одно вложенное условие не верно |

Пример условия «только в будние дни»:

```json
{
  "type": "week",
  "days": [2, 3, 4, 5, 6]
}
```

Пример условия «только с 09:00 до 18:00»:

```json
{
  "type": "time",
  "statement": { "above": "09:00" }
}
```

Сложное условие AND (температура > 20 И время ночное):

```json
{
  "type": "AND",
  "conditions": [
    { "type": "property", "endpoint": "SensorHub/bme1", "property": "temperature", "above": 20 },
    { "type": "time", "statement": { "below": "07:00" } },
    { "type": "time", "statement": { "above": "23:00" } }
  ]
}
```

## Действия (что выполняется)

| Тип | Поля | Назначение |
|---|---|---|
| `property` | `endpoint`, `property`, `statement` | Записать значение в показание элемента |
| `mqtt` | `topic`, `message`, `retain` | Опубликовать сообщение в MQTT |
| `state` | `name`, `value` | Установить внутреннее состояние автоматизации |
| `delay` | `delay` | Пауза (мс) между действиями |
| `lua` | `script` | Запустить Lua-скрипт из `/littlefs/scripts` |

Пример действия «включить реле GPIO 6» (через виртуальный SWITCH или PIN):

```json
{
  "type": "property",
  "endpoint": "SensorHub/relay1",
  "property": "value",
  "value": 1
}
```

Пример действия «опубликовать в MQTT»:

```json
{
  "type": "mqtt",
  "topic": "home/alert",
  "message": "Температура превысила порог!",
  "retain": false
}
```

Пример действия «запустить Lua-скрипт»:

```json
{
  "type": "lua",
  "script": "thermostat.lua"
}
```

Пример действия «пауза 2 секунды»:

```json
{
  "type": "delay",
  "delay": 2000
}
```

## Примеры готовых автоматизаций

### Пример 1. Термостат: обогрев при температуре ниже 18 °C, отключение при 20 °C

**Задача.** Управлять обогревателем (виртуальный SWITCH `heater`) по датчику `bme1/temperature` с гистерезисом.

```json
{
  "name": "Термостат обогрева",
  "note": "Включить обогрев <18 °C, выключить >20 °C",
  "mode": "single",
  "triggers": [
    {
      "type": "property",
      "endpoint": "SensorHub/bme1",
      "property": "temperature",
      "below": 18,
      "name": "Ниже порога"
    },
    {
      "type": "property",
      "endpoint": "SensorHub/bme1",
      "property": "temperature",
      "above": 20,
      "name": "Выше порога"
    }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "property",
      "endpoint": "SensorHub/heater",
      "property": "value",
      "value": 1,
      "triggerName": "Ниже порога"
    },
    {
      "type": "property",
      "endpoint": "SensorHub/heater",
      "property": "value",
      "value": 0,
      "triggerName": "Выше порога"
    }
  ]
}
```

### Пример 2. Освещение по расписанию (18:00 — 23:00)

**Задача.** Лампа на виртуальном SWITCH `lamp` включается в 18:00 и выключается в 23:00.

```json
{
  "name": "Освещение вечером",
  "mode": "single",
  "triggers": [
    { "type": "time", "time": "18:00", "name": "Включить" },
    { "type": "time", "time": "23:00", "name": "Выключить" }
  ],
  "conditions": [],
  "actions": [
    { "type": "property", "endpoint": "SensorHub/lamp", "property": "value", "value": 1, "triggerName": "Включить" },
    { "type": "property", "endpoint": "SensorHub/lamp", "property": "value", "value": 0, "triggerName": "Выключить" }
  ]
}
```

### Пример 3. Уведомление в MQTT при превышении влажности

**Задача.** Если влажность > 70 %, публиковать сообщение в MQTT-тему `home/alert/humidity`.

```json
{
  "name": "Высокая влажность",
  "debounce": 300000,
  "mode": "single",
  "triggers": [
    {
      "type": "property",
      "endpoint": "SensorHub/bme1",
      "property": "humidity",
      "above": 70,
      "name": "Влажность высокая"
    }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "mqtt",
      "topic": "home/alert/humidity",
      "message": "Влажность превысила 70 %!",
      "retain": false
    }
  ]
}
```

### Пример 4. Интервал: каждую минуту записывать состояние в виртуальный элемент

**Задача.** Каждые 60 секунд копировать текущую температуру в виртуальный INPUT `temp_log`.

```json
{
  "name": "Лог температуры каждую минуту",
  "mode": "queued",
  "triggers": [
    { "type": "interval", "interval": 60, "intervalUnit": "seconds", "name": "Каждую минуту" }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "property",
      "endpoint": "SensorHub/temp_log",
      "property": "value",
      "value": "{{ sensor:SensorHub/bme1/temperature }}"
    }
  ]
}
```

### Пример 5. Действие при запуске устройства

**Задача.** При старте установить состояние `boot_count` и оповестить по MQTT.

```json
{
  "name": "При старте",
  "mode": "single",
  "triggers": [
    { "type": "startup", "name": "Старт" }
  ],
  "conditions": [],
  "actions": [
    { "type": "state", "name": "boot_count", "value": 1 },
    { "type": "mqtt", "topic": "home/system/event", "message": "SensorHub запущен", "retain": false }
  ]
}
```

## Интеграция с Lua-скриптами

Автоматизация может запускать Lua-скрипт из каталога `/littlefs/scripts` через действие типа `lua`. В скрипте доступны все стандартные функции Lua API (`sensors`, `virtual_get`, `virtual_set`, `mqtt_publish`, `gpio_*` и т.д.).

### Пример: автоматизация вызывает Lua-скрипт термостата

**Шаг 1.** Создать файл `thermostat.lua` на вкладке «Скрипты»:

```lua
-- thermostat.lua — управляет обогревателем по гистерезису
local PIN = 6
local LOW, HIGH = 18, 20

function on_update()
  local t = sensors.bme1 and sensors.bme1.temperature
  if not t then return nil end
  if not state.ready then
    gpio_mode(PIN, 'out')
    state.ready, state.on = true, false
  end
  if not state.on and t < LOW then state.on = true end
  if state.on and t > HIGH then state.on = false end
  gpio_write(PIN, state.on and 1 or 0)
  return { heater = state.on and 1 or 0 }
end
```

**Шаг 2.** Создать автоматизацию, которая запускает скрипт при изменении температуры:

```json
{
  "name": "Термостат через Lua",
  "debounce": 10000,
  "mode": "single",
  "triggers": [
    {
      "type": "property",
      "endpoint": "SensorHub/bme1",
      "property": "temperature",
      "updates": 1,
      "name": "Температура изменилась"
    }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "lua",
      "script": "thermostat.lua"
    }
  ]
}
```

### Пример: Lua-скрипт как действие с параметром из триггера

Шаблоны `{{ triggerProperty }}` и `{{ triggerEndpoint }}` позволяют передать в скрипт контекст срабатывания:

```json
{
  "name": "Lua с параметром",
  "triggers": [
    {
      "type": "property",
      "endpoint": "SensorHub/sensor1",
      "property": "value",
      "name": "Сенсор"
    }
  ],
  "conditions": [],
  "actions": [
    {
      "type": "lua",
      "script": "react.lua"
    }
  ]
}
```

В `react.lua` можно использовать `{{ triggerProperty }}` и `{{ triggerEndpoint }}` для доступа к значению, вызвавшему срабатывание.

## HTTP API для автоматизаций

| Маршрут | Метод | Назначение |
|---|---|---|
| `/api/automations` | GET | Список всех автоматизаций и состояний |
| `/api/automations` | POST | Добавить/обновить автоматизацию (JSON тела) |
| `/api/automations/remove` | POST | Удалить автоматизацию (`{ "uuid": "..." }`) |
| `/api/automations/state` | POST | Установить/удалить внутреннее состояние (`{ "name": "...", "value": ... }`) |

Пример GET `/api/automations` возвращает JSON со списком автоматизаций и текущими состояниями.

---

**Назад:** [Графики](https://github.com/avaksru/SensorHub/wiki/RU-Graphs) · **Далее:** [Шаблоны](https://github.com/avaksru/SensorHub/wiki/RU-Templates)