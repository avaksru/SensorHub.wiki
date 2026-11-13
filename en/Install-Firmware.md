# Install the firmware

> [[ru/Install-Firmware|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

"Flashing" means writing the program into the board over a USB cable. You do it once, in the **Chrome browser**, with an ordinary USB cable (like a phone's).

**You will need:**

- An ESP32-C6 or ESP32 board (the name is printed on the board/module)
- A data-capable USB cable
  ⚠️ *A "charge-only" cable won't work — pick another one*
- A computer with the **Chrome** browser

---

## Step 1. Choose the firmware file

Open the releases page and download **one** file matching your board:

[github.com/avaksru/SensorHub/releases](https://github.com/avaksru/SensorHub/releases) → "Nightly release"

| If your board is… | USB flashing file |
|---|---|
| ESP32-**C6**, 8 MB flash (most common) | `marged_ESP32-C6_8mb_sensor_hub.bin` |
| ESP32-**C6**, 4 MB flash | `marged_ESP32-C6_4mb_sensor_hub.bin` |
| Classic ESP32, 4 MB flash | `marged_ESP32_4mb_sensor_hub.bin` |

💡 *Not sure about the megabytes? Look at the flash chip marking or the product page. For ESP32-C6 with an external 8 MB chip take "8mb"; for compact boards "4mb". You can re-flash at any time with the other file.*

💡 *The odd word "marged" in the file name comes from the build history — it is the "merged" image: one file contains everything from the very start to the end of the flash.*

Direct links (right-click → "Save link as…"):

- [marged_ESP32-C6_8mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32-C6_8mb_sensor_hub.bin)
- [marged_ESP32-C6_4mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32-C6_4mb_sensor_hub.bin)
- [marged_ESP32_4mb_sensor_hub.bin](https://github.com/avaksru/SensorHub/releases/download/nightly/marged_ESP32_4mb_sensor_hub.bin)

❓ *About the "Nightly release": it is the freshest build, updated automatically. See [all releases](https://github.com/avaksru/SensorHub/releases) — numbered stable releases appear there occasionally.*

## Step 2. Open the flashing tool

Open in Chrome:

👉 [**espressif.github.io/esptool-js**](https://espressif.github.io/esptool-js/)

It is the official tool; it runs in the browser — nothing to install.

## Step 3. Connect the board

1. Plug the USB cable into the board and the computer
2. In esptool-js:
   - Keep **Baud rate** `115200` (or accept the default)
   - Press **Connect**
   - Pick your port from the list (`COM5`, `/dev/ttyUSB0`…) → **Connect**

💡 *If the port list is empty or you get "Failed to connect":*
- *press **Connect** while **holding the BOOT button** on the board, release it after the connection starts;*
- *try another cable and another USB port (not through a hub).*

## Step 4. Set the address and the file

1. **Flash Address** — set it to `0x0` ← **this is mandatory, do not keep the default**
2. Press **Add file** and choose the downloaded `marged_*.bin`
3. Double-check it is the file for your board from Step 1

## Step 5. Flash

Press **Program**. A progress bar appears — wait 1–2 minutes, do not disconnect the board.

When finished, press the **RESET** button (or unplug–plug the cable). Done! 🎉

➡ Next: [[en/First-Start|First start]]

---

## Update over the air (OTA)

If the device already works, update it right from the panel, without a cable:

1. Download `ota_ESP32-C6_8mb_sensor_hub.bin` or `ota_ESP32_4mb_sensor_hub.bin` (same release; the file starts with `ota_`)
2. Open the panel → the **System** tab → "Firmware update (OTA)"
3. Choose the file → **Upload and flash** → wait 1–2 minutes, keep the power on

⚠️ *The `ota_*.bin` file is only for in-app updating. The very first flashing must be a `marged_*.bin` file over USB (Steps 1–5 above).*

❓ *If an over-the-air update was interrupted (power cut, Wi-Fi drop) — just flash `marged_*.bin` over USB as in the Steps.*

➡ ⬅ [[en/Home|Back: Home]] · ➡ [[en/First-Start|Next: First start]]