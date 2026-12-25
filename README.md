# Home Assistant

## Temperature dashboard

Shows the thermostat, inside and outside temperatures, the last 24 hours, the
forecast, and a 30-day trend of daily averages. Uses only built-in cards.

| File | Purpose |
| --- | --- |
| `dashboards/temperature.yaml` | The dashboard |
| `packages/temperature_dashboard.yaml` | Inside, outside and difference sensors |

### Install

1. Copy both files into your Home Assistant config folder, keeping the
   `dashboards/` and `packages/` folders.
2. In **both** files, replace `climate.your_thermostat` and
   `weather.your_weather` with your entity IDs (Developer Tools > States).
   If you use Celsius, also change `°F` to `°C` in the package file.
3. Add this to `configuration.yaml`, merging with any `homeassistant:` or
   `lovelace:` sections you already have:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages

   lovelace:
     dashboards:
       temperature-dashboard:
         mode: yaml
         title: Temperature
         icon: mdi:thermometer
         show_in_sidebar: true
         filename: dashboards/temperature.yaml
   ```

4. Check the configuration in Developer Tools > YAML, then restart.

The graphs that use the new sensors start empty and fill in over time.
