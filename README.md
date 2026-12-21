### ESPHome CYD Smart Thermostat – Home Assistant Integration

I've put together an ESPHome-based thermostat display using a Cheap Yellow Display (CYD) ESP32 with an ILI9341 touchscreen, integrated directly with Home Assistant. Note this is almost completely developed with A.I

**Features include:**

- Live room temperature and thermostat setpoint display.
- Temperature trend indicator showing rising, falling or steady temperatures.
- Tap the room temperature to toggle between temperature and humidity.
- Adjustable target temperature from 10°C to 25°C.
- Short button presses adjust by 0.5°C; holding adjusts by 0.1°C every second.
- HEAT and OFF controls directly operate the Home Assistant thermostat.
- Heating status with colour-coded indicators for Heating, Idle and Off.
- Live digital clock with flashing separator.
- Wi-Fi connection indicator and heating flame icon.
- Automatic screen dimming after 60 seconds of inactivity.
- Scheduled brightness adjustment: 10% overnight, 60% daytime, with touch-to-wake brightness.
- Smooth brightness transitions throughout the day and night.

The display uses LVGL for the interface, with Home Assistant providing the thermostat and sensor data.

All the main settings, including brightness levels, temperature limits, button increments, colours and screen layout, are configurable in the substitutions section at the top of the YAML.

A compact, fully touchscreen-operated thermostat interface without needing a separate physical thermostat controller.

**Hardware:** ESP32 CYD, ILI9341 display, XPT2046 touchscreen.

**Software:** ESPHome, LVGL and Home Assistant.
