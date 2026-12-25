# bambu-dashboard

A Grafana dashboard for the Bambu Lab H2C: print status, temperatures, AMS units and filament trays, the Vortek hotend rack and maintenance details.

```
Bambu Lab H2C → Home Assistant (Bambu Lab integration) → InfluxDB → Grafana
```

## Contents

| File | Description |
|---|---|
| `dashboards/bambu-h2c-dashboard.json` | The dashboard, ready to import into Grafana |

## What it shows

| Section | Panels |
|---|---|
| Print Overview | Status, current stage, progress, online |
| Current Job | Task, time remaining, finish time, layer and total layers, active tray, door |
| Temperatures | Left and right nozzles, bed and chamber, actual vs target |
| AMS Units | Humidity, temperature and drying per unit; tray color, material, percent and estimated grams remaining; humidity and temperature history |
| Hotend Rack (Vortek) | State, filament, nozzle, hours and wear for hotends 1–6; holder position and state |
| Maintenance & Diagnostics | Total print hours, fan speeds, Wi-Fi signal, HMS error count, firmware, MQTT connection mode |

## Requirements

- Home Assistant with the [Bambu Lab integration](https://github.com/greghesp/ha-bambulab)
- InfluxDB 2.x, written to by the [Home Assistant InfluxDB integration](https://www.home-assistant.io/integrations/influxdb/)
- Grafana with an InfluxDB data source that uses the **Flux** query language. The dashboard was built on Grafana 13.4.1.

## Setup

### 1. Add the printer to Home Assistant

Install the Bambu Lab integration (available through HACS) and add your printer. The dashboard expects entity names that start with `h2c_`, such as `sensor.h2c_print_status`.

### 2. Send Home Assistant data to InfluxDB

The queries expect this layout:

| Item | Expected |
|---|---|
| Bucket | `homeassistant` |
| Tag | `entity_id`, without the domain (`h2c_print_status`) |
| Fields | `state` for text, `value` for numbers, plus entity attributes such as `remain`, `color_str` and `name_str` |
| Measurement | The unit (`°C`, `%`, `h`), or `units` for entities without one |

#### Connection

Set up the connection in the Home Assistant UI: go to **Settings → Devices & services → Add integration → InfluxDB**, choose InfluxDB 2.x and enter:

| Field | Value |
|---|---|
| URL | `http://<influxdb-host>:8086` |
| Organization | Your InfluxDB organization |
| Bucket | `homeassistant` |
| Token | An InfluxDB token with write access to the bucket |
| Verify SSL | Off for plain HTTP |

#### Options

Options such as the default measurement, tags and filters are still set in `configuration.yaml`:

```yaml
influxdb:
  default_measurement: units
```

Restart Home Assistant after changing this file. If you filter which entities are recorded, include the printer's and AMS units' `sensor` and `binary_sensor` entities, among others shown by the integration.

If your `influxdb:` block still has connection settings (`api_version`, `host`, `port`, `ssl`, `token`, `organization`, `bucket`), Home Assistant imports them into the UI. Once the connection appears under **Devices & services**, remove those keys from the file. See the [integration documentation](https://www.home-assistant.io/integrations/influxdb/).

### 3. Import the dashboard

1. In Grafana, go to **Dashboards → New → Import**.
2. Upload `dashboards/bambu-h2c-dashboard.json`.
3. Set the variables at the top of the dashboard.

| Variable | Meaning | Default |
|---|---|---|
| `datasource` | InfluxDB data source | Select yours |
| `bucket` | InfluxDB bucket | `homeassistant` |
| `device` | Entity name prefix for the printer | `h2c` |

For a printer with a different prefix, edit the options of the `device` variable.

## How the data behaves

- Home Assistant records a value when it changes, so an idle printer may write nothing for hours. Current-value panels and tables show the latest reading from the past **30 days**, whatever time range is selected.
- History graphs follow the selected time range. The AMS history graphs may omit units whose readings did not change in that range.
- AMS units are discovered automatically: `h2c_ams_<N>_…` is labelled **AMS Pro N** and `h2c_ams_ht_<N>_…` is labelled **AMS HT N**.
- When the printer is idle, the Current Job row can show details from the last print.

## Updating the dashboard

After editing in Grafana, open **Export**, copy the JSON and replace `dashboards/bambu-h2c-dashboard.json`, then commit. Keep the `uid` (`bambu-h2c-dashboard`) so that an import updates the existing dashboard.

## Troubleshooting

| Symptom | Check |
|---|---|
| All panels are empty | The `datasource` and `bucket` variables, and that Home Assistant is writing to InfluxDB |
| Some panels are empty | That the entity exists in Home Assistant with the expected name and is being recorded |
| Color swatches are missing or show HTML | Your Grafana version must support Markdown table cells |

## License

[Apache 2.0](LICENSE)
