# First start

> [[ru/First-Start|🇷🇺 Русский]] · [[en/Home|🇬🇧 English]]

The board is flashed — great. Now let's join it to your Wi-Fi and open the panel.

💡 *The device forgives mistakes: whenever Wi-Fi is not configured or the connection fails, it opens its own little Wi-Fi network so you can connect and fix everything.*

## Step 1. Power the board on

Plug the USB cable into any charger (or your computer). In a few seconds a new Wi-Fi network appears on your phone or computer:

- Network name: **SensorHub-AP**
- Password: **sensorhub123**

## Step 2. Join SensorHub-AP

Connect to this network like to any Wi-Fi:

- Phone: Settings → Wi-Fi → pick SensorHub-AP → enter the password
- Computer: click the network icon → pick SensorHub-AP

⚠️ *Your phone may warn "this network has no internet access" — that's by design, it's the device's internal network. Stay connected.*

## Step 3. Open the device address

Type this into your browser:

```
http://192.168.4.1
```

The SensorHub control panel opens.

## Step 4. Enter your Wi-Fi

1. In the panel open the **Connection** tab
2. In **SSID (Wi-Fi network name)** enter your home network name
3. In **Wi-Fi password** enter its password
4. Press **Save/Connect**

⚠️ *ESP32 works with **2.4 GHz** networks only — it cannot see 5 GHz networks. If your router is dual-band, pick the 2.4 GHz one.*

## Step 5. Note the new address

As soon as the board joins your home network, `192.168.4.1` stops working — the panel now lives on the device's regular IP address. The panel shows the new IP right before switching over — **write it down**, e.g. `192.168.1.42`.

❓ *Missed it? The device shows up in the router's client list as **SensorHUB**; or briefly take its Wi-Fi offline again — it will open SensorHub-AP and show the IP once more.*

## Step 6. Open the panel at the new address

On the same phone/computer (it is back on your normal Wi-Fi now):

```
http://192.168.1.42      ← your IP from Step 5
```

## Step 7. Set the time

At the bottom of the **Connection** tab:

1. **NTP server** — keep the default or enter `pool.ntp.org` (a source of exact time)
2. **Time zone** — pick or enter yours, for example:
   - `MSK-3` — Moscow (UTC+3)
   - the rule is "name minus offset": Vladivostok `VLAT-10`, Samara `SAMT-4`, Berlin `CET-1CEST,M3.5.0,M10.5.0/3`, New York `EST5EDT,M3.2.0,M11.1.0`
3. Save

Now `date_str()` in scripts and journal lines show the correct local time.

➡ Done! Now add your first sensor: [[en/Web-Interface|Web interface → Sensors]]

➡ ⬅ [[en/Install-Firmware|Back: Install firmware]] · ➡ [[en/Web-Interface|Next: Web interface]]