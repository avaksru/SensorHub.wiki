# For the advanced

> [[ru/For-Advanced|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

A short page for the curious: what's inside, how to build the firmware yourself, what REST API the device has. A normal user doesn't need any of this — useful when you want to extend.

## What the firmware is made of

ESP-IDF 6.1 C++, assembled from ~30 components (each under `components/` in the sources):

| Component | What it does |
|---|---|
| `sensor_manager`, `sensor_abstraction`, 12 adapters | scheduled polling of every sensor, a cache, a common interface |
| `bus_i2c`, `onewire_shared`, `adc_shared`, `ledc_shared` | I2C/1-Wire buses, ADC and LEDC channels shared between sensors and scripts |
| `http_api` (+ the single-file `web/index.html`) | the HTTP server with REST API and the embedded web UI |
| `wifi_manager`, `time_sync` | Wi-Fi and the fallback AP; SNTP time with a time zone |
| `mqtt_manager` | the MQTT client (publishes what your scripts send) |
| `lua_runtime` | Lua 5.5: `on_update` scripts / `on_frame` LED animations |
| `storage_nvs`, `storage_littlefs`, `config_store`, `virtual_state` | settings in NVS, scripts and files in LittleFS, backups |
| `rgb_led`, `web_console`, `app_config`, `gpio_map` | WS2812/PWM light, serial log mirrored into the browser, field docs, the safe GPIO list |

Startup order (`app_main.cpp`): browser log → file system → NVS → virtual elements and the time zone → SNTP → Lua → sensors → HTTP API → Wi-Fi → MQTT → polling.

## Building from sources

- [ESP-IDF](https://github.com/espressif/esp-idf) **v6.1**; also [esp-iot-solution](https://github.com/espressif/esp-iot-solution) (stock `i2c_bus`, `bme280`, `aht20`, `sht3x`, `ntc_driver` components; builds are pinned to commit `5fbb2597b88f21ec41e952f81292ccd6ae569761`)
- Board variants differ by:
  - `partitions.csv` (ESP32, 4 MB, OTA), `partitions_c6_4mb_noota.csv`, `partitions_c6_8mb_ota.csv`
  - `sdkconfig.defaults` + `sdkconfig.c6_4mb_noota` / `sdkconfig.c6_8mb_ota`
- Local build (Windows): `.\build_firmware.ps1` or `.\build_firmware.ps1 -Variant esp32c6-8mb-ota`
- CI: `.github/workflows/firmware.yml` — every push builds all 3 variants and refreshes the [nightly release](https://github.com/avaksru/SensorHub/releases/tag/nightly); numbered releases are dispatched manually from Actions

## REST API (short)

The server is on the same device — plain HTTP. The full route list:

| Route | Method | What it does |
|---|---|---|
| `/api/telemetry` | GET | latest readings of all elements |
| `/api/config` | GET/POST | the whole element configuration |
| `/api/sensors/supported` | GET | supported drivers and types |
| `/api/control` | POST | ON/OFF/value (PIN/SWITCH elements) |
| `/api/virtual` | GET/POST | virtual INPUT/SWITCH values |
| `/api/wifi`, `/api/wifi/status` | GET/POST, GET | Wi-Fi settings and status |
| `/api/mqtt`, `/api/mqtt/status` | GET/POST, GET | MQTT settings and status |
| `/api/time` | GET/POST | NTP server and time zone |
| `/api/scripts` (+ `/?file=`) | GET/POST/DELETE | list/read/write/delete scripts |
| `/api/scripts/test` | POST | run a script once (result, journal) |
| `/api/effects` (+ `?file=`) | GET/POST/DELETE | same for animation files |
| `/api/rgb/effect` | POST | enable a built-in or Lua effect |
| `/api/i2c/scan` | POST | scan the I2C bus |
| `/api/system` | GET | CPU/RAM/storage/tasks/Lua/uptime |
| `/api/ota` | GET/POST | OTA status / firmware update |
| `/api/backup` | GET/POST | settings+scripts backup |
| `/api/reboot` | POST | reboot |
| `/api/log`, `/api/log/ws` | GET, WS | journal snapshot / live feed |

Telemetry format: `{"<id>": {"<attribute>": <number>}, ...}`. All script files live in `/littlefs/scripts`; Lua sensor elements reference them by file name.

## The full Lua API

The full list is in the script editor's "Reference" (the **Scripts** tab) and in the cheat sheet at the end of [[en/Lua-Script-Examples|Script examples]]. Implementation: `components/lua_runtime/lua_runtime.cpp`.

## Sources

- The code: [github.com/avaksru/SensorHub](https://github.com/avaksru/SensorHub)
- Questions and wishes: [project Issues](https://github.com/avaksru/SensorHub/issues)
- Firmware: the [releases page](https://github.com/avaksru/SensorHub/releases)

➡ ⬅ [[en/Troubleshooting-and-FAQ|Back: Troubleshooting & FAQ]] · [[en/Home|🏠 To the start]]