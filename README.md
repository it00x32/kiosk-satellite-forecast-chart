# Forecast Chart – Kiosk Satellite Native Dashboard Card

No-code weather forecast card for [Kiosk Satellite](https://github.com/jxlarrea/kiosk-satellite) Native Dashboards (requires **2026.12.3** or later).

## Features

- **Current weather header:** Condition icon, localized condition text, location name, temperature, and humidity.
- **Optional external sensors:** Override the displayed temperature and/or humidity with your own sensor entities (e.g. a local outdoor weather station); falls back to the weather entity when left empty.
- **3–7 day forecast chart:** Weekday labels, condition icons, smooth high/low temperature curves with point markers and degree labels, precipitation bars (`mm`, shown when `> 0`), and a baseline with day ticks.
- **Background toggle:** Optional weather-aware atmospheric sky gradient rendered with radial gradients (zero blur passes for smooth scrolling on slower devices), plus an optional **animated weather background** (sun glow & rays, drifting clouds, rain, lightning flashes, snow, twinkling stars on clear nights, fog mist, and wind streaks), or a clean dark card matching dark dashboard skins when toggled off.
- **Lightweight & no code:** Pure JSON template (`~35 KB` ZIP including the icon), no Java code, no external images or fonts, zero Gaussian blur passes. Animations run only when **Animated weather background** is enabled and strictly for the current condition.

## Settings

After adding the card (**Add card → Information → Forecast Chart**, default size `6×4`), you can configure:

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| **Weather** (`entity`) | Entity (`weather`) | — | Home Assistant weather entity supplying current state and daily forecast. |
| **Location name** (`name`) | Text | Entity name | Optional subtitle shown under the condition text. |
| **Temperature sensor** (`temperature_entity`) | Entity (`sensor`) | — | Optional sensor overriding the current temperature. |
| **Humidity sensor** (`humidity_entity`) | Entity (`sensor`) | — | Optional sensor overriding the current humidity. |
| **Forecast days** (`days`) | Number (`3–7`) | `7` | Number of daily forecast columns to display. |
| **Weather sky background** (`sky_background`) | Switch | `true` | Draws a condition-based sky gradient behind the card (`false` uses a plain dark background). |
| **Animated weather background** (`animated_background`) | Switch | `true` | Animates the sky background based on the current weather condition (`false` keeps it completely static with 0 animation frames). |

## Privacy & Data

This is a **no-code** plugin. It executes no code, makes no network requests, and sends no data anywhere. It only reads the Home Assistant entities you select in the card settings.

## Installation

### Community Plugins (Recommended)

Forecast Chart is listed in [Community Plugins](https://kiosksatellite.com/plugins/). Use the button below to open it in your Kiosk Satellite and install it.

[![Install in Kiosk Satellite](https://kiosksatellite.com/img/badges/plugin-add.svg)](https://kiosksatellite.com/redirect/plugin/?repository=it00x32/kiosk-satellite-forecast-chart)

Or search for `Forecast Chart` in **Settings > Plugin Manager > Browse plugins** in Kiosk Satellite.

### Manual

1. Open **Settings > Plugin Manager** in Kiosk Satellite and turn on **Enable Plugins**.
2. Choose **Add plugin**, paste `https://github.com/it00x32/kiosk-satellite-forecast-chart` and choose **Preview**.
3. Review the plugin and choose **Trust and install**.
4. Add **Add card → Information → Forecast Chart** to your native dashboard.

## Local build

```sh
python3 tools/build.py
```

Upload the resulting `dist/forecast-chart-*.zip` via **Plugin Manager → Developer Tools → Install from ZIP**.
