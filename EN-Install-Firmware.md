# Install the Firmware

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-Install-Firmware) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-Install-Firmware)

Installing the firmware means writing the device program into the board over a USB cable. The procedure is performed once, in the Google Chrome browser, with a data-capable cable.

**Required:**

- An ESP32-C6 or ESP32 board (the model is printed on the board)
- A USB cable supporting data transfer
- A computer with the Chrome browser

**Important.** Charge-only cables do not provide data transfer — use another cable.

---

## Step 1. Choosing the firmware file

Download one file matching your board from the [releases page](https://github.com/avaksru/SensorHub/releases) (the "Nightly release"):

| Board | USB flashing file | Notes |
|---|---|---|
| ESP32-C6, 8 MB flash | `marged_ESP32-C6_8mb_sensor_hub.bin` | Has OTA, more space for scripts |
| ESP32-C6, 4 MB flash | `marged_ESP32-C6_4mb_sensor_hub.bin` | No OTA |
| Classic ESP32, 4 MB flash | `marged_ESP32_4mb_NoOTA_sensor_hub.bin` | No OTA: more application space, USB update only |
| ESP32-S3, 16 MB flash | `marged_ESP32-S3_16mb_sensor_hub.bin` | Has OTA, maximum space for scripts and application |

**Note.** Confirm the flash size from the memory chip marking or the product description. The firmware variant may be changed at any time by re-flashing.

Direct links (right-click → "Save link as…"):

- [marged_ESP32-C6_8mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32-C6_8mb_sensor_hub.bin)
- [marged_ESP32-C6_4mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32-C6_4mb_sensor_hub.bin)
- [marged_ESP32_4mb_NoOTA_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32_4mb_NoOTA_sensor_hub.bin)
- [marged_ESP32-S3_16mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32-S3_16mb_sensor_hub.bin)

**Note.** Files with the `marged_` prefix contain a complete flash image intended for initial flashing. Files `ota_*.bin` are used only for over-the-air updates from the web interface. The NoOTA variant can only be updated over USB.

## Step 2. Opening the flashing tool

Open in Chrome: [espressif.github.io/esptool-js](https://espressif.github.io/esptool-js/) — the official Espressif utility running in the browser without installation.

## Step 3. Connecting the board

1. Connect the board to the computer
2. Keep **Baud rate** at `115200` and press **Connect**
3. Select the board's port from the list (`COM5`, `/dev/ttyUSB0` etc.) and confirm **Connect**

**If the connection fails.** Press **Connect** while holding the **BOOT** button on the board; release it once the procedure starts. Also check the cable and the USB port (avoid hubs). If the port does not appear in the OS, install the CP210x or CH340 driver depending on the board's chip.

## Step 4. Setting the address and selecting the file

1. In **Flash Address** enter `0x0`. This value is mandatory; the offered default must not be kept
2. Press **Add file** and select the downloaded `marged_*.bin`
3. Cross-check the file against the table in Step 1

## Step 5. Writing the firmware

Press **Program** and wait for completion (1–2 minutes); do not disconnect the board during the process. Then press **RESET** or re-plug the cable.

Next: [First Start](https://github.com/avaksru/SensorHub/wiki/EN-First-Start).

---

## Over-the-air update (OTA)

For an already configured device, updates are performed from the web interface, without a cable:

1. Download `ota_ESP32-C6_8mb_sensor_hub.bin` or `ota_ESP32-S3_16mb_sensor_hub.bin` (matching your OTA-capable board). For No-OTA boards (ESP32-C6 4 MB and classic ESP32) updates are only possible over USB.
2. Open the panel → the **System** tab → "Firmware update (OTA)".
3. Select the file and press **Upload and flash**; for 1–2 minutes keep the power on and stay on the page.

**Important.** `marged_*.bin` files are not suitable for OTA; they are written only over USB (Steps 1–5).

**If an update is interrupted** (power or connection loss) — flash `marged_*.bin` over USB as described above; settings are preserved.

---
**Back:** [Getting started](https://github.com/avaksru/SensorHub/wiki/EN-Home) · **Next:** [First Start](https://github.com/avaksru/SensorHub/wiki/EN-First-Start)
