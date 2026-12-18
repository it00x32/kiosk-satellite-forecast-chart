# Forecast Chart – Kiosk Satellite Native Dashboard Card

No-code weather card plugin for [Kiosk Satellite](https://github.com/jxlarrea/kiosk-satellite) Native Dashboards (requires **2026.12.3** or later).

## Features

- **Current weather header:** Condition icon, localized condition text, location name, temperature, and humidity.
- **Optional external sensors:** Override the displayed temperature and/or humidity with your own sensor entities (e.g. a local outdoor weather station); falls back to the weather entity when left empty.
- **3–7 day forecast chart:** Weekday labels, condition icons, smooth high/low temperature curves with point markers and degree labels, precipitation bars (`mm`, shown when `> 0`), and a crisp baseline with day ticks.
- **Background toggle:** Optional weather-aware atmospheric sky gradient with soft blurred cloud/sun glows, or a clean dark card matching dark dashboard skins when toggled off.

## Install from GitHub

1. Open **Plugin Manager** on your Kiosk Satellite device or in Remote Admin (port `2324`).
2. Install from GitHub repository: `it00x32/kiosk-satellite-forecast-chart`.
3. Enable **Forecast Chart**, then add **Add card → Information → Forecast Chart** to your native dashboard (default size `6×4`).

## Local build

```sh
python3 tools/build.py
```

Upload the resulting `dist/forecast-chart-*.zip` via **Plugin Manager → Developer Tools → Install from ZIP**.
