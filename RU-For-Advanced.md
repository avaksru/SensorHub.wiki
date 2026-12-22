# Для продвинутых

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-For-Advanced) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-For-Advanced)

Краткая справка по внутреннему устройству, сборке из исходников и REST API. Для обычного использования сведения не требуются.

## Состав прошивки

Прошивка построена на ESP-IDF 6.1 (C++) из примерно 30 компонентов (каталог `components/` исходников):

| Компонент | Назначение |
|---|---|
| `sensor_manager`, `sensor_abstraction`, 12 адаптеров | опрос датчиков по расписанию, кэш, общий интерфейс |
| `bus_i2c`, `onewire_shared`, `adc_shared`, `ledc_shared` | шины I2C/1-Wire, общий доступ к АЦП и каналам LEDC |
| `http_api` (+ одностраничный `web/index.html`) | HTTP-сервер с REST API и встроенным веб-интерфейсом |
| `wifi_manager`, `time_sync` | Wi-Fi и резервная точка доступа; SNTP-синхронизация с часовым поясом |
| `mqtt_manager` | клиент MQTT (публикуются сообщения сценариев) |
| `lua_runtime` | Lua 5.5: сценарии `on_update` и анимации `on_frame` |
| `storage_nvs`, `storage_littlefs`, `config_store`, `virtual_state` | настройки в NVS, файлы сценариев в LittleFS, резервные копии |
| `rgb_led`, `web_console`, `app_config`, `gpio_map` | управление WS2812/PWM, трансляция журнала в браузер, описания полей, список безопасных GPIO |

Порядок инициализации (`app_main.cpp`): журнал в браузер → файловая система → NVS → виртуальные элементы и часовой пояс → SNTP → Lua → датчики → HTTP API → Wi-Fi → MQTT → опрос.

## Сборка из исходников

- [ESP-IDF](https://github.com/espressif/esp-idf) **v6.1**; требуется также [esp-iot-solution](https://github.com/espressif/esp-iot-solution) (компоненты `i2c_bus`, `bme280`, `aht20`, `sht3x`, `ntc_driver`; сборки фиксируются на коммите `5fbb2597b88f21ec41e952f81292ccd6ae569761`)
- Варианты плат различаются файлами:
  - `partitions_esp32_4mb_noota.csv` (ESP32, 4 МБ, без OTA), `partitions_c6_4mb_noota.csv` (ESP32-C6, 4 МБ, без OTA), `partitions_c6_8mb_ota.csv` (ESP32-C6, 8 МБ, с OTA), `partitions_s3_16mb_ota.csv` (ESP32-S3, 16 МБ, с OTA)
  - `sdkconfig.defaults` + `sdkconfig.esp32_4mb_noota` / `sdkconfig.c6_4mb_noota` / `sdkconfig.c6_8mb_ota` / `sdkconfig.s3_16mb_ota`
- Локальная сборка (Windows): `.\build_firmware.ps1` или `.\build_firmware.ps1 -Variant esp32c6-8mb-ota` / `esp32s3-16mb-ota`
- CI: `.github/workflows/firmware.yml` — каждое обновление собирает четыре варианта и публикует [nightly-релиз](https://github.com/avaksru/SensorHub/releases/tag/nightly); нумерованные релизы создаются вручную через Actions

## REST API (кратко)

Сервер размещается на устройстве и отвечает по HTTP. Перечень маршрутов:

| Маршрут | Метод | Назначение |
|---|---|---|
| `/api/telemetry` | GET | актуальные показания всех элементов |
| `/api/config` | GET/POST | конфигурация элементов |
| `/api/sensors/supported` | GET | перечень поддерживаемых драйверов и типов |
| `/api/control` | POST | управление (элементы PIN/SWITCH) |
| `/api/virtual` | GET/POST | значения виртуальных INPUT/SWITCH |
| `/api/wifi`, `/api/wifi/status` | GET/POST, GET | настройки и состояние Wi-Fi |
| `/api/mqtt`, `/api/mqtt/status` | GET/POST, GET | настройки и состояние MQTT |
| `/api/time` | GET/POST | NTP-сервер и часовой пояс |
| `/api/scripts` (+ `/?file=`) | GET/POST/DELETE | список, чтение, запись, удаление сценариев |
| `/api/scripts/test` | POST | разовый запуск сценария (результат, журнал) |
| `/api/effects` (+ `?file=`) | GET/POST/DELETE | то же для файлов анимаций |
| `/api/rgb/effect` | POST | включение встроенного или Lua-эффекта |
| `/api/i2c/scan` | POST | сканирование шины I2C |
| `/api/system` | GET | CPU/RAM/хранилище/задачи/Lua/время работы |
| `/api/ota` | GET/POST | состояние и OTA-обновление прошивки |
| `/api/backup` | GET/POST | резервная копия настроек и сценариев |
| `/api/reboot` | POST | перезагрузка |
| `/api/log`, `/api/log/ws` | GET, WS | снимок журнала / потоковая передача |

Формат телеметрии: `{"<идентификатор>": {"<атрибут>": <число>}, ...}`. Файлы сценариев хранятся в `/littlefs/scripts`; элементы-сценарии ссылаются на них по имени файла.

## Полный Lua API

Перечень функций приведён в разделе «Справочник» редактора сценариев (вкладка «Скрипты») и в конце страницы [Примеры скриптов](https://github.com/avaksru/SensorHub/wiki/RU-Lua-Script-Examples). Реализация: `components/lua_runtime/lua_runtime.cpp`.

## Исходные материалы

- Исходный код: [github.com/avaksru/SensorHub](https://github.com/avaksru/SensorHub)
- Вопросы и предложения: [Issues проекта](https://github.com/avaksru/SensorHub/issues)
- Прошивки: [страница релизов](https://github.com/avaksru/SensorHub/releases)

---
**Назад:** [Диагностика и вопросы](https://github.com/avaksru/SensorHub/wiki/RU-Troubleshooting-and-FAQ) · [К началу](https://github.com/avaksru/SensorHub/wiki/RU-Home)
