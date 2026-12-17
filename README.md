# Server Cooling Fan Controller

ESPHome-based server rack fan controller on a LILYGO T-ETH-Lite ESP32-S3 (W5500 Ethernet).

## Features

- **Temperature-driven fan curve** from two DS18B20 sensors, smoothed with an EMA
  and loaded from a JSON file (`fan_curves/default.json`)
- **RPM monitoring** of 4 fans with per-fan fault detection, each fan's check
  can be switched off (`Fan N Fault Check`) if its tach signal is unusable
- **Manual override** button for full speed operation
- **ST7789V display** with temperature, fan speed and control mode
- **Runtime tracking** with persistent storage and reset button
- **Bluetooth proxy** for Home Assistant

## Hardware

- LILYGO T-ETH-Lite ESP32-S3
- DS18B20 temperature sensors
- ST7789V display

## Provisioning

The firmware ships **unprovisioned**: `api:` has an empty `encryption:` block, so
Home Assistant sets the API key on first connection. `provisioning:` limits that
window to 15 minutes after boot; once it expires, power-cycle the device to reopen it.
Requires ESPHome 2026.7.0 or newer.

## Files

- `serverCoolingFanController.yaml` - Main ESPHome configuration
- `project.yaml` - Project metadata read by the CI workflows
- `fan_curves/default.json` - Default fan curve
- `docs/gpio_pinout.md` - GPIO pin assignments
