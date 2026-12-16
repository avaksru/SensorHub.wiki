# Firmware HTTP API

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-HTTP-API) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-HTTP-API)

SensorHub's built-in web server (port **80**) provides a full REST API. All responses are JSON. The API is used by the web interface and available for external integration (Home Assistant, custom scripts, etc.).

Base URL: `http://<device-address>/api/…`

## General information

| Item | Value |
|---|---|
| Protocol | HTTP (port 80) |
| Data format | JSON (`application/json`) |
| Authentication | none (local network) |
| Encoding | UTF-8 |

## Route overview

| Group | Route | Method | Purpose |
|---|---|---|---|
| System | `/` | GET | Web interface (HTML) |
| System | `/api/reboot` | POST | Reboot device |
| System | `/api/system` | GET | CPU/RAM/storage/tasks/Lua/uptime |
| Configuration | `/api/config` | GET/POST | Element configuration (sensors, relays, etc.) |
| Configuration | `/api/sensors/supported` | GET | Supported drivers and types |
| Wi-Fi | `/api/wifi` | GET/POST | Wi-Fi settings |
| Wi-Fi | `/api/wifi/status` | GET | Wi-Fi connection status |
| MQTT | `/api/mqtt` | GET/POST | MQTT settings |
| MQTT | `/api/mqtt/status` | GET | MQTT connection status |
| Time | `/api/time` | GET/POST | NTP server, timezone, local time |
| Telemetry | `/api/telemetry` | GET | Current readings of all elements |
| Virtual elements | `/api/virtual` | GET/POST | INPUT/SWITCH values |
| Thermostats | `/api/thermostat` | POST | Control virtual thermostats (hysteresis, weather, PID) |
| Control | `/api/control` | POST | Control PIN/SWITCH (0/1) |
| Scripts | `/api/scripts` | GET/POST/DELETE | List/read/write/delete Lua scripts |
| Scripts | `/api/scripts/test` | POST | One-time script run (result + log) |
| Effects | `/api/effects` | GET/POST/DELETE | List/read/write/delete effect files |
| Effects | `/api/rgb/effect` | POST | Enable built-in or Lua effect |
| Log | `/api/log` | GET | Snapshot of event log |
| Log | `/api/log/ws` | GET | WebSocket log stream |
| I2C | `/api/i2c/scan` | POST | Scan I2C bus |
| Recorder (graphs) | `/api/recorder/config` | GET/POST/DELETE | Chart configuration and data |
| Recorder (graphs) | `/api/recorder/data` | GET | Chart points (raw / hourly aggregates) |
| Backup | `/api/backup` | GET/POST | Export/import configuration, scripts and automations |
| Automations | `/api/automations` | GET/POST | List and edit automations |
| Automations | `/api/automations/remove` | POST | Remove automation |
| Automations | `/api/automations/state` | POST | Manage internal state |
| OTA | `/api/ota` | GET/POST | OTA status and firmware update (file) |
| OTA | `/api/ota/upgrade` | POST | Update from GitHub nightly release |

---

## System

### GET / — web interface

Returns the single-page HTML application (gzip compressed). This is the main control panel.

### POST /api/reboot

Reboots the device.

**Response:** `{"status":"rebooting"}` (device reboots in ~300 ms).

### GET /api/system

Combined device status: CPU load, free RAM, LittleFS usage, FreeRTOS task list, Lua state, uptime.

---

## Element configuration

### GET /api/config

Returns the full configuration of all elements (sensors, relays, virtual elements, etc.).

### POST /api/config

Replaces the element configuration and applies it immediately. Request body is JSON in the same format returned by GET.

### GET /api/sensors/supported

Returns the list of supported drivers and sensor/actuator types.

---

## Wi-Fi

### GET /api/wifi

Returns Wi-Fi settings (SSID, password is not returned, AP mode).

### POST /api/wifi

Saves Wi-Fi settings and applies them. Body: JSON with network fields.

### GET /api/wifi/status

Connection status: `sta_connected`, IP address, AP SSID, RSSI, disconnect reason.

---

## MQTT

### GET /api/mqtt

MQTT settings (broker, port, login, password not returned, topic prefix, client_id).

### POST /api/mqtt

Saves MQTT settings and applies them (reconnects to broker).

### GET /api/mqtt/status

MQTT status: `enabled`, `connected`, `last_error`.

---

## Time

### GET /api/time

Returns timezone, NTP server, sync flag, UNIX epoch, local time and device uptime.

### POST /api/time

Sets timezone (`tz`) and/or NTP server (`ntp`). Changes take effect without reboot.

**Example:** `{"tz":"MSK-3","ntp":"pool.ntp.org"}`

---

## Telemetry

### GET /api/telemetry

Current readings of all elements in the format:

```json
{
  "bme1": { "temperature": 21.4, "humidity": 45.2, "pressure": 1013 },
  "relay1": { "value": 1 }
}
```

---

## Virtual elements (INPUT/SWITCH)

### GET /api/virtual

Returns values of all virtual elements: `kind` (input/switch), `text`, `num` (if numeric).

### POST /api/virtual

Writes a value to a virtual element.

**Example:** `{"id":"night","value":1}`

---

## Controlling actuators

### POST /api/control

Toggles a PIN (GPIO) or virtual SWITCH element.

**Example:** `{"id":"relay1","value":1}`

---

## Scripts (Lua)

### GET /api/scripts

Without `name` — list of all scripts in `/littlefs/scripts` with metadata (hooks, errors, execution stats).

With `?name=name.lua` — source text of the specified script.

### POST /api/scripts

Saves a script. Request body is the script text; parameter `?name=name.lua` sets the file name.

Scripts are reloaded automatically after saving.

### DELETE /api/scripts

Deletes a script. Parameter `?name=name.lua`.

### POST /api/scripts/test

One-time script run (blocking, up to 3 s). Returns `on_update()` result and `log()` output.

**Example:** `?name=demo.lua`

---

## Effects (LED strip)

### GET /api/effects

List of effect files (same as scripts, in `/littlefs/scripts`).

### POST /api/effects

Save an effect file.

### DELETE /api/effects

Delete an effect file.

### POST /api/rgb/effect

Enable built-in effect (`none`, `blink`, etc.) or Lua animation (`fx:name.lua`).

---

## Event log

### GET /api/log

Snapshot of recent log entries (used by the web console).

### GET /api/log/ws

WebSocket log stream in real time.

---

## I2C scan

### POST /api/i2c/scan

I2C bus scan with deep probing of found devices.

**Example:** `{"bus":"I2C_0","sda_gpio":21,"scl_gpio":22}`

---

## Data recorder (graphs)

### GET /api/recorder/config

All recorder parameter configurations + LittleFS usage.

### POST /api/recorder/config

Add/update a parameter for `sensor` + `attr`.

**Example:**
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

Limits: `max_raw_points` 240–2880, `max_hour_points` 168–1440. Daily aggregates (365 days) are built automatically.

### DELETE /api/recorder/config

Delete parameter history: `?sensor=bme1&attr=temperature`.

### GET /api/recorder/data

Chart points. See [Graphs](https://github.com/avaksru/SensorHub/wiki/EN-Graphs) for parameter details and examples.

**Parameters:** `sensor`, `attr`, `start`, `end`, `limit`, `offset`.

---

## Backup

### GET /api/backup

Export current configuration: sensors, all Lua scripts, automations and recorder configuration in one JSON file. Wi-Fi/MQTT are not included (they contain secrets).

### POST /api/backup

Restore from export file. File type must be `sensor_hub_config`, version `1`. Restore overwrites the automation list if automations are present in the file.

---

## Automations

### GET /api/automations

List of all automations and their current states.

### POST /api/automations

Add or update an automation (JSON body). Requires `name`, `triggers`, `actions`.

### POST /api/automations/remove

Remove an automation: `{"uuid":"..."}`.

### POST /api/automations/state

Set or delete internal state: `{"name":"...","value":...}`.

Detailed description is on the [Automations](https://github.com/avaksru/SensorHub/wiki/EN-Automations) page.

---

## OTA (firmware update)

### GET /api/ota

OTA slot state, current firmware version, GitHub download status (`dl_status`, `dl_progress`, `dl_err`).

### POST /api/ota

Upload firmware as a binary image in the request body. The device reboots after a successful write.

### POST /api/ota/upgrade

Start background download and install of the GitHub nightly build. Immediate response: `{"status":"started"}`. Download status is read via `GET /api/ota`.

---

## Integration example (curl)

Get sensor readings:

```bash
curl http://192.168.1.100/api/telemetry
```

Turn on relay:

```bash
curl -X POST http://192.168.1.100/api/control \
  -H "Content-Type: application/json" \
  -d '{"id":"relay1","value":1}'
```

Save Lua script:

```bash
curl -X POST "http://192.168.1.100/api/scripts?name=demo.lua" \
  -H "Content-Type: text/plain" \
  --data-binary @demo.lua
```

---

**Back:** [Advanced Topics](https://github.com/avaksru/SensorHub/wiki/EN-For-Advanced) · [Home](https://github.com/avaksru/SensorHub/wiki/EN-Home)
