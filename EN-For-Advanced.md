# Advanced Topics

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-For-Advanced) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-For-Advanced)

A brief reference on the internal design, building from sources and the REST API. Not required for regular use.

## Firmware composition

The firmware runs on ESP-IDF 6.1 (C++) assembled from approximately 30 components (the `components/` directory of the sources):

| Component | Purpose |
|---|---|
| `sensor_manager`, `sensor_abstraction`, 12 adapters | scheduled sensor polling, a cache, a common interface |
| `bus_i2c`, `onewire_shared`, `adc_shared`, `ledc_shared` | the I2C/1-Wire buses, shared ADC and LEDC channel access |
| `http_api` (+ the single-page `web/index.html`) | an HTTP server with the REST API and the embedded web interface |
| `wifi_manager`, `time_sync` | Wi-Fi and the backup access point; SNTP sync with a time zone |
| `mqtt_manager` | the MQTT client (publishes the scripts' messages) |
| `lua_runtime` | Lua 5.5: `on_update` scripts and `on_frame` animations |
| `storage_nvs`, `storage_littlefs`, `config_store`, `virtual_state` | settings in NVS, script files in LittleFS, backups |
| `rgb_led`, `web_console`, `app_config`, `gpio_map` | WS2812/PWM control, the journal mirrored to the browser, field docs, the safe GPIO list |

The initialisation order (`app_main.cpp`): the browser journal → the file system → NVS → virtual elements and the time zone → SNTP → Lua → sensors → HTTP API → Wi-Fi → MQTT → polling.

## Building from sources

- [ESP-IDF](https://github.com/espressif/esp-idf) **v6.1**; [esp-iot-solution](https://github.com/espressif/esp-iot-solution) is also required (the `i2c_bus`, `bme280`, `aht20`, `sht3x`, `ntc_driver` components; builds are pinned to commit `5fbb2597b88f21ec41e952f81292ccd6ae569761`)
- Board variants differ by:
  - `partitions_esp32_4mb_noota.csv` (ESP32, 4 MB, no OTA), `partitions_c6_4mb_noota.csv` (ESP32-C6, 4 MB, no OTA), `partitions_c6_8mb_ota.csv` (ESP32-C6, 8 MB, OTA), `partitions_s3_16mb_ota.csv` (ESP32-S3, 16 MB, OTA)
  - `sdkconfig.defaults` + `sdkconfig.esp32_4mb_noota` / `sdkconfig.c6_4mb_noota` / `sdkconfig.c6_8mb_ota` / `sdkconfig.s3_16mb_ota`
- A local build (Windows): `.\build_firmware.ps1` or `.\build_firmware.ps1 -Variant esp32c6-8mb-ota` / `esp32s3-16mb-ota`
- CI: `.github/workflows/firmware.yml` — every update builds four variants and publishes the [nightly release](https://github.com/avaksru/SensorHub/releases/tag/nightly); numbered releases are created manually via Actions

## REST API (summary)

The server runs on the device and answers plain HTTP. The route list:

| Route | Method | Purpose |
|---|---|---|
| `/api/telemetry` | GET | latest readings of all elements |
| `/api/config` | GET/POST | the element configuration |
| `/api/sensors/supported` | GET | supported drivers and types |
| `/api/control` | POST | control (PIN/SWITCH elements) |
| `/api/virtual` | GET/POST | virtual INPUT/SWITCH values |
| `/api/wifi`, `/api/wifi/status` | GET/POST, GET | Wi-Fi settings and state |
| `/api/mqtt`, `/api/mqtt/status` | GET/POST, GET | MQTT settings and state |
| `/api/time` | GET/POST | NTP server, time zone |
| `/api/scripts` (+ `/?file=`) | GET/POST/DELETE | script listing, reading, writing, deletion |
| `/api/scripts/test` | POST | a single script run (result, journal) |
| `/api/effects` (+ `?file=`) | GET/POST/DELETE | the same for animation files |
| `/api/rgb/effect` | POST | enabling a built-in or Lua effect |
| `/api/i2c/scan` | POST | I2C bus scan |
| `/api/system` | GET | CPU/RAM/storage/tasks/Lua/uptime |
| `/api/ota` | GET/POST | OTA state and firmware update |
| `/api/backup` | GET/POST | settings+scripts backup |
| `/api/reboot` | POST | reboot |
| `/api/log`, `/api/log/ws` | GET, WS | journal snapshot / live feed |

The telemetry format: `{"<id>": {"<attribute>": <number>}, ...}`. Script files are stored in `/littlefs/scripts`; Lua sensor elements reference them by file name.

## The full Lua API

The function list is given in the editor's "Reference" section (the "Scripts" tab) and at the end of the [Script Examples](https://github.com/avaksru/SensorHub/wiki/EN-Lua-Script-Examples) page. Implementation: `components/lua_runtime/lua_runtime.cpp`.

## Source materials

- Source code: [github.com/avaksru/SensorHub](https://github.com/avaksru/SensorHub)
- Questions and suggestions: [project Issues](https://github.com/avaksru/SensorHub/issues)
- Firmware: the [releases page](https://github.com/avaksru/SensorHub/releases)

---
**Back:** [Troubleshooting and FAQ](https://github.com/avaksru/SensorHub/wiki/EN-Troubleshooting-and-FAQ) · [To the start](https://github.com/avaksru/SensorHub/wiki/EN-Home)
