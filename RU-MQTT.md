# MQTT

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-MQTT) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-MQTT)

## О протоколе

MQTT — протокол обмена сообщениями по модели «издатель — подписчик»:

- Сообщения передаются через **брокер** — сервер (программа Mosquitto, интеграция в Home Assistant, облачный сервис);
- **Тема** — адрес сообщения, например `/sensorhub/kitchen/temp`;
- Устройства **публикуют** сообщения в темы; системы умного дома читают их.

SensorHub отправляет ваши сообщения брокеру через Wi-Fi.

## Шаг 1. Подготовка брокера

Если брокер отсутствует, установите аддон **Mosquitto** в Home Assistant либо программу Mosquitto на выделенный узел сети. При наличии брокера переходите к шагу 2.

## Шаг 2. Настройка устройства

1. Откройте панель → вкладка **Подключение** → карточка **MQTT**
2. Заполните поля:
   - **Broker URI** — адрес брокера, например `mqtt://192.168.1.10:1883`
   - **Пользователь**, **Пароль** — если брокер требует аутентификацию
   - **Префикс тем** — по умолчанию `/sensorhub`
3. Включите переключатель **Включить MQTT**
4. Нажмите **Сохранить**

Состояние соединения отображается у заголовка карточки: зелёный индикатор — соединение установлено.

## Шаг 3. Публикация данных сценарием

**Важно.** Устройство самостоятельно ничего не публикует — тем и форматом сообщений управляет пользователь через сценарии. Пример репортёра (раз в период — вся телеметрия одним сообщением JSON):

```lua
-- mqtt.lua: добавьте элемент lua/SCRIPT, Файл: mqtt.lua, Период опроса: 10000
function on_update()
  if not mqtt_connected() then return nil end
  mqtt_publish('/sensorhub/all', json_encode(sensors))
  return nil
end
```

Пример публикации отдельного значения приведён в рецепте № 9 на странице [Примеры скриптов](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Script-Examples).

**Важно.** Показания хранятся как числа float32 — `json_encode` печатает их с «хвостом» (например, `21.40000095`). Если в сообщении нужна фиксированная разрядность, соберите JSON вручную через `string.format` — округление работает только так; см. рецепт № 8 в [Примерах скриптов](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Script-Examples).

## Получение данных из MQTT (подписка)

Устройство умеет не только публиковать, но и **подписываться** на внешние темы. Подписка настраивается в Lua-сценарии.

### Функции

- `mqtt_subscribe(topic)` — подписаться на тему. Возвращает `true` или `nil, ошибка`. Можно вызывать в `on_update()`; удобно делать это один раз, например проверяя флаг в `state`.
- `on_mqtt_message(topic, payload, data)` — вызывается при получении сообщения. `payload` — строка, `data` — таблица, если payload разобрался как JSON, иначе `nil`.

Поддерживаются MQTT wildcard:

- `+` — один уровень, например `/sensorhub/+/temp`;
- `#` — многоуровневый, например `/sensorhub/kitchen/#`.

Подписки сохраняются внутри устройства и автоматически восстанавливаются после переподключения к брокеру.

### Пример: чтение влажности с другого устройства

```lua
local timeout_ms = 20000

if not state.subscribed then
  local ok, err = mqtt_subscribe("/SensorHUB/fd/custom/6055F9F6F754")
  if not ok then
    log("Ошибка MQTT-подписки: " .. tostring(err))
  else
    state.subscribed = true
  end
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
  if received_at ~= 0 and time_ms() - received_at <= timeout_ms then
    return { humidity = state.humidity, valid = 1, last = lastT }
  end

  state.humidity = nil
  return { valid = 0, last = lastT }
end
```

Сценарий подписывается на JSON-сообщение другого SensorHub, извлекает влажность из объекта `SCD40x` и возвращает её как собственное показание. Если сообщений не было дольше `timeout_ms`, показание помечается недействительным (`valid = 0`).

### Ограничения

- Входящие MQTT-сообщения для Lua ставятся в очередь; при переполнении (более 16) старые сообщения отбрасываются.
- `on_mqtt_message` вызывается из той же задачи Lua, что и `on_update`, поэтому обработка должна быть быстрой.

## О темах

- Имена тем определяются пользователем; префикс из настроек — рекомендация, а не ограничение;
- Для управления темами из одной константы:

```lua
local PRE = '/sensorhub'
mqtt_publish(PRE .. '/kitchen/temp', '21.4')
```

- Каждое устройство подключается к брокеру с уникальным клиентским идентификатором, формируемым автоматически из MAC-адреса.

## Интеграция с Home Assistant

1. В Home Assistant включите брокер (аддон Mosquitto) и интеграцию MQTT
2. В SensorHub укажите `mqtt://<адрес-сервера-HA>:1883` и учётные данные Home Assistant
3. Добавьте сценарий-репортёр (шаг 3)
4. В Home Assistant: Настройки → Устройства и службы → «Добавить интеграцию» → MQTT → настройте MQTT-сенсор вручную:

```yaml
# configuration.yaml: значение считывается из темы
mqtt:
  sensor:
    - name: "Кухня температура"
      state_topic: "/sensorhub/kitchen/temp"
      unit_of_measurement: "°C"
```

**Примечание.** Возможно также публиковать единое сообщение JSON (`json_encode`) раз в период и разбирать его шаблонными сенсорами; для начала проще отдельные темы, как в рецепте № 9.

---
**Назад:** [Свет и эффекты](https://github.com/avaksru/SensorHub/wiki/RU-LED-Effects) · **Далее:** [Диагностика и вопросы](https://github.com/avaksru/SensorHub/wiki/RU-Troubleshooting-and-FAQ)