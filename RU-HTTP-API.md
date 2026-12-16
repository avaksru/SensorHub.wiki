# HTTP API прошивки

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-HTTP-API) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-HTTP-API)

Встроенный веб-сервер SensorHub (порт **80**) предоставляет полноценный REST API. Все ответы — в формате JSON. API используется веб-интерфейсом и доступно для внешней интеграции (Home Assistant, własные скрипты и т.д.).

Базовый URL: `http://<адрес-устройства>/api/…`

## Общие сведения

| Элемент | Значение |
|---|---|
| Протокол | HTTP (порт 80) |
| Формат данных | JSON (`application/json`) |
| Аутентификация | не требуется (локальная сеть) |
| Кодировка | UTF-8 |

## Обзор маршрутов

| Группа | Маршрут | Метод | Назначение |
|---|---|---|---|
| Система | `/` | GET | Веб-интерфейс (HTML) |
| Система | `/api/reboot` | POST | Перезагрузка устройства |
| Система | `/api/system` | GET | CPU/RAM/хранилище/задачи/Lua/uptime |
| Конфигурация | `/api/config` | GET/POST | Конфигурация элементов (сенсоры, реле и т.д.) |
| Конфигурация | `/api/sensors/supported` | GET | Перечень поддерживаемых драйверов и типов |
| Wi-Fi | `/api/wifi` | GET/POST | Настройки Wi-Fi |
| Wi-Fi | `/api/wifi/status` | GET | Состояние подключения Wi-Fi |
| MQTT | `/api/mqtt` | GET/POST | Настройки MQTT |
| MQTT | `/api/mqtt/status` | GET | Состояние подключения MQTT |
| Время | `/api/time` | GET/POST | NTP-сервер, часовой пояс, локальное время |
| Телеметрия | `/api/telemetry` | GET | Актуальные показания всех элементов |
| Виртуальные элементы | `/api/virtual` | GET/POST | Значения INPUT/SWITCH |
| Термостаты | `/api/thermostat` | POST | Управление виртуальными термостатами (гистерезис, погода, ПИД) |
| Управление | `/api/control` | POST | Управление PIN/SWITCH (0/1) |
| Скрипты | `/api/scripts` | GET/POST/DELETE | Список/чтение/запись/удаление Lua-скриптов |
| Скрипты | `/api/scripts/test` | POST | Разовый запуск скрипта (результат + журнал) |
| Эффекты | `/api/effects` | GET/POST/DELETE | Список/чтение/запись/удаление файлов эффектов |
| Эффекты | `/api/rgb/effect` | POST | Включить встроенный или Lua-эффект |
| Лог | `/api/log` | GET | Снимок журнала событий |
| Лог | `/api/log/ws` | GET | WebSocket-поток журнала |
| I2C | `/api/i2c/scan` | POST | Сканирование шины I2C |
| Регистратор (графики) | `/api/recorder/config` | GET/POST/DELETE | Конфигурация и данные графиков |
| Регистратор (графики) | `/api/recorder/data` | GET | Точки графика (raw / часовые агрегаты) |
| Резервная копия | `/api/backup` | GET/POST | Экспорт/импорт конфигурации, скриптов и автоматизаций |
| Автоматизации | `/api/automations` | GET/POST | Список и редактирование автоматизаций |
| Автоматизации | `/api/automations/remove` | POST | Удаление автоматизации |
| Автоматизации | `/api/automations/state` | POST | Управление внутренним состоянием |
| OTA | `/api/ota` | GET/POST | Состояние и обновление прошивки (файл) |
| OTA | `/api/ota/upgrade` | POST | Обновление из ночного релиза GitHub |

---

## Система

### GET / — веб-интерфейс

Возвращает single-page HTML-приложение (сжато gzip). Это основная панель управления.

### POST /api/reboot

Перезагружает устройство.

**Ответ:** `{"status":"rebooting"}` (устройство перезагрузится через ~300 мс).

### GET /api/system

Сводное состояние устройства: загрузка CPU, свободная RAM, занятость LittleFS, список задач FreeRTOS, состояние Lua, время работы.

---

## Конфигурация элементов

### GET /api/config

Возвращает полную конфигурацию всех элементов (сенсоры, реле, виртуальные элементы и т.д.).

### POST /api/config

Заменяет конфигурацию элементов и применяет её немедленно. Тело запроса — JSON в том же формате, что возвращает GET.

### GET /api/sensors/supported

Возвращает перечень поддерживаемых драйверов и типов датчиков/исполнительных устройств.

---

## Wi-Fi

### GET /api/wifi

Возвращает настройки Wi-Fi (SSID, пароль не возвращается, режим AP).

### POST /api/wifi

Сохраняет настройки Wi-Fi и применяет их. Тело: JSON с полями сети.

### GET /api/wifi/status

Состояние подключения: `sta_connected`, IP-адрес, SSID точки доступа, RSSI, причина отключения.

---

## MQTT

### GET /api/mqtt

Настройки MQTT (брокер, порт, логин, пароль не возвращается, префикс тем, client_id).

### POST /api/mqtt

Сохраняет настройки MQTT и применяет (переподключение к брокеру).

### GET /api/mqtt/status

Состояние MQTT: `enabled`, `connected`, `last_error`.

---

## Время

### GET /api/time

Возвращает часовой пояс, NTP-сервер, признак синхронизации, UNIX-epoch, локальное время и uptime устройства.

### POST /api/time

Устанавливает часовой пояс (`tz`) и/или NTP-сервер (`ntp`). Изменения вступают в силу без перезагрузки.

**Пример:** `{"tz":"MSK-3","ntp":"pool.ntp.org"}`

---

## Телеметрия

### GET /api/telemetry

Актуальные показания всех элементов в формате:

```json
{
  "bme1": { "temperature": 21.4, "humidity": 45.2, "pressure": 1013 },
  "relay1": { "value": 1 }
}
```

---

## Виртуальные элементы (INPUT/SWITCH)

### GET /api/virtual

Возвращает значения всех виртуальных элементов: `kind` (input/switch), `text`, `num` (если числовое).

### POST /api/virtual

Записывает значение в виртуальный элемент.

**Пример:** `{"id":"night","value":1}`

---

## Управление исполнительными элементами

### POST /api/control

Переключает элемент PIN (GPIO) или виртуальный SWITCH.

**Пример:** `{"id":"relay1","value":1}`

---

## Скрипты (Lua)

### GET /api/scripts

Без параметра `name` — список всех скриптов в `/littlefs/scripts` с метаданными (хуки `on_update`/`on_frame`, ошибки, статистика выполнения).

С параметром `?name=имя.lua` — исходный текст указанного скрипта.

### POST /api/scripts

Сохраняет/source скрипт. Тело запроса — текст скрипта, параметр `?name=имя.lua` задаёт имя файла.

После сохранения скрипты перезагружаются автоматически.

### DELETE /api/scripts

Удаляет скрипт. Параметр `?name=имя.lua`.

### POST /api/scripts/test

Разовый запуск скрипта (блокирующий, до 3 с). Возвращает результат `on_update()` и журнал `log()`.

**Пример:** `?name=demo.lua`

---

## Эффекты (светодиодная лента)

### GET /api/effects

Список файлов эффектов (те же файлы, что и скрипты, в каталоге `/littlefs/scripts`).

### POST /api/effects

Сохранить файл эффекта.

### DELETE /api/effects

Удалить файл эффекта.

### POST /api/rgb/effect

Включить встроенный эффект (`none`, `blink` и т.д.) или Lua-анимацию (`fx:имя.lua`).

---

## Журнал событий

### GET /api/log

Снимок последних записей журнала (используется веб-консолью).

### GET /api/log/ws

WebSocket-поток журнала в реальном времени.

---

## Сканирование I2C

### POST /api/i2c/scan

Сканирование шины I2C с глубокой проверкой найденных устройств.

**Пример:** `{"bus":"I2C_0","sda_gpio":21,"scl_gpio":22}`

---

## Регистратор данных (графики)

### GET /api/recorder/config

Конфигурация всех параметров регистратора + занятость LittleFS.

### POST /api/recorder/config

Добавить/обновить параметр для `sensor` + `attr`.

**Пример:**
```json
{
  "sensor": "bme1",
  "attr": "temperature",
  "debounce": 60,
  "threshold": 0.2,
  "max_raw_points": 1440,
  "max_hour_points": 720,
  "enabled": true
}
```

Лимиты: `max_raw_points` 240–2880, `max_hour_points` 168–1440. Суточные агрегаты (365 дней) формируются автоматически.

### DELETE /api/recorder/config

Удалить историю параметра: `?sensor=bme1&attr=temperature`.

### GET /api/recorder/data

Точки графика. Подробное описание параметров и примеров — на странице [Графики](https://github.com/avaksru/SensorHub/wiki/RU-Graphs).

**Параметры:** `sensor`, `attr`, `start`, `end`, `limit`, `offset`.

---

## Резервная копия

### GET /api/backup

Экспорт текущей конфигурации: сенсоры, все Lua-скрипты, автоматизации и конфигурация регистратора в одном JSON-файле. Wi-Fi/MQTT не включаются (содержат секреты).

### POST /api/backup

Восстановление из файла экспорта. Тип файла должен быть `sensor_hub_config`, версия `1`. Восстановление перезаписывает список автоматизаций, если они присутствуют в файле.

---

## Автоматизации

### GET /api/automations

Список всех автоматизаций и их текущих состояний.

### POST /api/automations

Добавить или обновить автоматизацию (JSON тела). Требуются поля `name`, `triggers`, `actions`.

### POST /api/automations/remove

Удалить автоматизацию: `{"uuid":"..."}`.

### POST /api/automations/state

Установить или удалить внутреннее состояние: `{"name":"...","value":...}`.

Подробное описание — на странице [Автоматизации](https://github.com/avaksru/SensorHub/wiki/RU-Automations).

---

## OTA (обновление прошивки)

### GET /api/ota

Состояние OTA-слотов, версия текущей прошивки, статус загрузки с GitHub (`dl_status`, `dl_progress`, `dl_err`).

### POST /api/ota

Загрузить прошивку в виде бинарного образа в теле запроса. Устройство перезагрузится после успешной записи.

### POST /api/ota/upgrade

Запустить фоновое скачивание и установку ночной сборки из GitHub. Ответ сразу: `{"status":"started"}`. Статус загрузки читается через `GET /api/ota`.

---

## Пример интеграции (curl)

Получение показаний датчиков:

```bash
curl http://192.168.1.100/api/telemetry
```

Включение реле:

```bash
curl -X POST http://192.168.1.100/api/control \
  -H "Content-Type: application/json" \
  -d '{"id":"relay1","value":1}'
```

Сохранение Lua-скрипта:

```bash
curl -X POST "http://192.168.1.100/api/scripts?name=demo.lua" \
  -H "Content-Type: text/plain" \
  --data-binary @demo.lua
```

---

**Назад:** [Для продвинутых](https://github.com/avaksru/SensorHub/wiki/RU-For-Advanced) · [К началу](https://github.com/avaksru/SensorHub/wiki/RU-Home)