# SCADA Simulator (Option 1: Node-RED Internal)

## Quick Start
1) Install Docker & Docker Compose.
2) In this folder, run:
   docker compose up -d

Services:
- Node-RED:   http://localhost:1880
- InfluxDB:   http://localhost:8086  (org=lab, bucket=scada, user=admin / admin1234, token=admintoken-123456)
- Grafana:    http://localhost:3000  (user=admin / admin1234)
- MQTT:       mqtt://localhost:1883  (anonymous demo)

## Node-RED
- The flow is preloaded at ./nodered/flows.json
- It simulates:
  * Tank level + pump control
  * Boiler temperature + heater control
  * Alarms (low level, overheat)
- It publishes telemetry to MQTT topics:
  plant/tank1/level
  plant/boiler1/temp
  plant/pump1/state
  plant/valve1/pos
  plant/alarm/lowlevel
  plant/alarm/overheat
- Commands (publish with any MQTT client):
  plant/pump1/cmd            (0/1)
  plant/valve1/cmd           (0..100)
  plant/tank1/setpoint       (0..100)
  plant/boiler1/setpoint     (e.g., 60)
  plant/boiler1/heater_cmd   (0/1)

## InfluxDB
- The flow writes directly via HTTP line protocol to:
  /api/v2/write?org=lab&bucket=scada&precision=s
- Token is set via env: INFLUX_TOKEN=admintoken-123456

## Grafana
- Import dashboard from ./grafana/scada_dashboard.json
- On import, select the InfluxDB data source you create:
  * URL: http://influxdb:8086
  * Organization: lab
  * Token: admintoken-123456
  * Default bucket: scada

## Next Steps
- Add Node-RED Dashboard UI (install palette 'node-red-dashboard') for sliders and buttons.
- Swap internal sim with Modbus/OPC UA later without changing the rest of the stack.