# Barbara Certified Edge Administrator: lab files

Files for the lab of the Barbara certification course **Edge Administrator**
(Level 1). In the lab you register a node, deploy five Marketplace
applications and verify that data flows from a simulated CNC machine to a
Grafana dashboard.

The same files are used by the Barbara Academy Quickstart:
<https://academy.barbara.tech/quickstart/>.

## Contents

| File (in `lab-files/`) | What it is |
|---|---|
| `cnc01_timeseries_2h_5s.csv` | Two hours of CNC machine data, one row every 5 seconds, for the Industrial Data Simulator (upload it to the `csv-files` folder with Filebrowser) |
| `app_config_ids.json` | App Config of the Industrial Data Simulator |
| `flow_oee_calculator.json` | Node-RED flow that calculates OEE; paste it in the App Config of Node-RED |
| `app_config_ingester.json` | App Config of the MQTT-Influxdb Ingester |
| `app_config_grafana.json` | App Config of Grafana with the **CNC Machine Status** dashboard |

## Architecture

```
Industrial Data Simulator -> MQTT Broker -> Node-RED (OEE) -> MQTT Broker
        -> MQTT-Influxdb Ingester -> InfluxDB -> Grafana
```

All the applications come from Barbara Marketplace. Default credentials of the
Marketplace applications: user `bbruser`, password `bbrpassword`.

## License

Apache-2.0, see `LICENSE`.
