# Graphs setup

Graphs show how sensor readings change over time. The device keeps history in three scales: raw points, hourly aggregates and daily aggregates. You configure how often to write points and how many to keep; daily aggregates (avg/min/max) for the last 365 days are stored automatically.

## Where to configure

Open the sensor card on the **Sensors** tab and press the **📈 Chart & history** button. The chart settings dialog will open.

## Settings fields

| Field | What to enter | Range | Example |
|---|---|---|---|
| Sensor | Select a sensor from the list | — | SCD40 |
| Parameter | Which value to record | — | co2 |
| Record interval, s | How often to save a point (seconds) | ≥ 1 | 10 |
| Change threshold | Save only if the value changed by at least this. 0 means always | ≥ 0 | 0 |
| Raw points | How many recent detailed points to keep | 240–2880 | 1440 |
| Hour points | How many hourly averages to keep for long history | 168–1440 | 720 |
| Record | Enable or disable recording | — | On |

**Aggregation.** Hourly avg/min/max is computed from raw points every hour; daily avg/min/max is computed every day. Daily aggregates are kept for 365 days regardless of the configured limits.

## Chart time range

The chart dialog has scale buttons: **2 h**, **8 h**, **24 h**, **7 d**, **30 d**, **1 y**. For long ranges the device automatically loads hourly or daily aggregates when raw points are no longer available.

## Example configurations

### Example 1: CO₂ every 10 seconds

You want to see CO₂ changes almost in real time.

| Field | Value |
|---|---|
| Sensor | SCD40 |
| Parameter | co2 |
| Record interval, s | 10 |
| Change threshold | 0 |
| Raw points | 1440 |
| Hour points | 720 |
| Record | enabled |

With a 10-second interval, 1440 raw points last ~4 hours. The 720 hourly points extend history to about a month, and daily aggregates cover a year.

### Example 2: Temperature every minute

Temperature changes slowly, so record less often.

| Field | Value |
|---|---|
| Sensor | BME1 |
| Parameter | temperature |
| Record interval, s | 60 |
| Change threshold | 0.5 |
| Raw points | 1440 |
| Hour points | 720 |
| Record | enabled |

With a 1-minute interval and threshold 0.5, a point is recorded only when temperature changes by at least half a degree. 1440 points ≈ one day. The 720 hourly points cover about a month; daily aggregates are available for the full year.

## Buttons at the bottom

- **Save subscription** — save settings and start recording
- **Delete recording** — remove this sensor's history
- **Cancel** — close without changes

---

**Back:** [Web Interface](https://github.com/avaksru/SensorHub/wiki/EN-Web-Interface) · **Next:** [Automations](https://github.com/avaksru/SensorHub/wiki/EN-Automations)

