# Для продвинутых

> [[ru/Home|🇷🇺 Русский]] · [[en/For-Advanced|🇬🇧 English]]

Короткая страница для любопытных: что внутри, как собрать прошивку самому, какие есть REST API. Пользователю это знать не нужно — но пригодится, если захочется расширить.

## Из чего состоит прошивка

Прошивка — ESP-IDF 6.1 на C++, собранная из ~30 компонентов (каждый в `components/` исходников):

| Компонент | Что делает |
|---|---|
| `sensor_manager`, `sensor_abstraction`, 12 адаптеров | опрос всех датчиков по расписанию, кэш, общий интерфейс |
| `bus_i2c`, `onewire_shared`, `adc_shared`, `ledc_shared` | шины I2C/1-Wire, АЦП и LEDC-каналы (поделённые между датчиками и скриптами) |
| `http_api` (+ `web/index.html` в одном файле) | HTTP-сервер с REST API и встраиваемый веб-интерфейс |
| `wifi_manager`, `time_sync` | Wi-Fi и fallback-точка доступа; SNTP-в время с часовым поясом |
| `mqtt_manager` | брокер-клиент MQTT (публикует ваши скрипты) |
| `lua_runtime` | Lua 5.5: скрипты `on_update` / светодиодные анимации `on_frame` |
| `storage_nvs`, `storage_littlefs`, `config_store`, `virtual_state` | настройки в NVS, скрипты и файлы во LittleFS, резервные копии |
| `rgb_led`, `web_console`, `app_config`, `gpio_map` | свет WS2812/PWM, зеркалирование лога в браузер, описания полей, безопасный список GPIO |

Запуск по порядку (`app_main.cpp`): лог в браузер → файловая система → NVS → виртуальные элементы и часовой пояс → SNTP → Lua → датчики → HTTP API → Wi-Fi → MQTT → опрос.

## Сборка из исходников

- [ESP-IDF](https://github.com/espressif/esp-idf) **v6.1**; также нужен [esp-iot-solution](https://github.com/espressif/esp-iot-solution) (штатные компоненты `i2c_bus`, `bme280`, `aht20`, `sht3x`, `ntc_driver`; сборки пинятся на коммит `5fbb2597b88f21ec41e952f81292ccd6ae569761`)
- Варианты плат различаются файлами:
  - `partitions.csv` (ESP32, 4 МБ, OTA), `partitions_c6_4mb_noota.csv`, `partitions_c6_8mb_ota.csv`
  - `sdkconfig.defaults` + `sdkconfig.c6_4mb_noota` / `sdkconfig.c6_8mb_ota`
- Локальная сборка (Windows): `.\build_firmware.ps1` или `.\build_firmware.ps1 -Variant esp32c6-8mb-ota`
- CI: `.github/workflows/firmware.yml` — каждый push собирает все 3 варианта и обновляет [nightly-релиз](https://github.com/avaksru/SensorHub/releases/tag/nightly); релизы номеров — вручную из Actions

## REST API (кратко)

Сервер отвечает на то же самое устройство, по HTTP. Полный список (сборка регистрирует все эти маршруты):

| Маршрут | Метод | Что делает |
|---|---|---|
| `/api/telemetry` | GET | свежие показания всех элементов |
| `/api/config` | GET/POST | конфигурация всех элементов |
| `/api/sensors/supported` | GET | список поддерживаемых драйверов и типов |
| `/api/control` | POST | ВКЛ/ВЫКЛ/значение (элементы PIN/SWITCH) |
| `/api/virtual` | GET/POST | значения виртуальных INPUT/SWITCH |
| `/api/wifi`, `/api/wifi/status` | GET/POST, GET | настройки и статус Wi-Fi |
| `/api/mqtt`, `/api/mqtt/status` | GET/POST, GET | настройки и статус MQTT |
| `/api/time` | GET/POST | NTP-сервер и часовой пояс |
| `/api/scripts` (+ `/?file=`) | GET/POST/DELETE | список/содержимое/запись/удаление скриптов |
| `/api/scripts/test` | POST | разовый запуск скрипта (результат, журнал) |
| `/api/effects` (+ `?file=`) | GET/POST/DELETE | то же для анимационных файлов |
| `/api/rgb/effect` | POST | включить встроенный или Lua-эффект |
| `/api/i2c/scan` | POST | сканирование шины I2C |
| `/api/system` | GET | CPU/RAM/хранилище/задачи/Lua/аптайм |
| `/api/ota` | GET/POST | статус/обновление прошивки по воздуху |
| `/api/backup` | GET/POST | резервная копия настроек и скриптов |
| `/api/reboot` | POST | перезагрузка |
| `/api/log`, `/api/log/ws` | GET, WS | снимок журнала / потоковая связь |

Формат телеметрии: `{"<id>": {"<атрибут>": <число>}, ...}`. Все файлы скриптов живут в `/littlefs/scripts`, элементы-датчики Lua ссылаются на них по имени файла.

## Полный Lua API

Весь список функций — в «Справочнике» редактора скриптов (вкладка **Скрипты** → Справочник) и на странице [[ru/Lua-Script-Examples|Примеры скриптов]] (шпаргалка в конце). Реализация: `components/lua_runtime/lua_runtime.cpp`.

## Исходный код

- Сами исходники: [github.com/avaksru/SensorHub](https://github.com/avaksru/SensorHub)
- Вопросы и пожелания: [Issues проекта](https://github.com/avaksru/SensorHub/issues)
- Прошивки: [страница релизов](https://github.com/avaksru/SensorHub/releases)

➡ ⬅ [[ru/Troubleshooting-and-FAQ|Назад: Вопросы и решения]] · [[ru/Home|🏠 К началу]]