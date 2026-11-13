# First Start

> [🇷🇺 Русский](https://github.com/avaksru/SensorHub/wiki/RU-First-Start) · [🇬🇧 English](https://github.com/avaksru/SensorHub/wiki/EN-First-Start)

This section describes joining the device to a Wi-Fi network and opening the control panel.

**Note.** When the Wi-Fi network is not configured, or the connection fails, the device automatically opens its own access point used for setup.

## Step 1. Powering the device

Connect the board to a USB power source. Within several seconds a new Wi-Fi network appears on your client:

- Network name (SSID): **SensorHub-AP**
- Password: **sensorhub123**

## Step 2. Joining SensorHub-AP

Connect to this network on your phone or computer as to a regular Wi-Fi network.

**Note.** The operating system may report that the network has no Internet access — this is expected; the network is used to reach the device.

## Step 3. Opening the device address

In the browser open:

```
http://192.168.4.1
```

The SensorHub control panel will open.

## Step 4. Entering your home network parameters

1. Open the **Connection** tab
2. In the Wi-Fi name field (SSID) enter your network name
3. In the password field enter the network password
4. Press **Save / Connect**

**Important.** The board supports **2.4 GHz** networks only; 5 GHz networks are not visible. With a dual-band router select the 2.4 GHz network.

## Step 5. Recording the new address

After joining the home network, `192.168.4.1` stops working — the panel becomes reachable at the device's IP address in your network. The panel displays the new address immediately before switching; write it down, e.g. `192.168.1.42`.

**If the address was not recorded:** the device appears in the router's client list as **SensorHUB**, or you can return the device to setup mode (see above) — the panel will display the address once more.

## Step 6. Opening the panel at the new address

On the same client (after returning to your network) open:

```
http://192.168.1.42
```

(the address from Step 5).

## Step 7. Configuring time

At the bottom of the **Connection** tab:

1. **NTP server** — keep the default or enter `pool.ntp.org`
2. **Time zone** — select or enter a value in the "name — offset" format, for example:
   - `MSK-3` — Moscow (UTC+3)
   - `VLAT-10` — Vladivostok, `SAMT-4` — Samara
   - `CET-1CEST,M3.5.0,M10.5.0/3` — Berlin (with daylight saving)
   - `EST5EDT,M3.2.0,M11.1.0` — New York
3. Save the settings

Afterwards `date_str()` and `os.date()` in scripts return local time.

---
**Back:** [Install the Firmware](https://github.com/avaksru/SensorHub/wiki/EN-Install-Firmware) · **Next:** [Web Interface](https://github.com/avaksru/SensorHub/wiki/EN-Web-Interface)