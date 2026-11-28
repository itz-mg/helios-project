# HELIOS β€” Autonomous Energy Guardian

Tabletop neighborhood microgrid demonstrator built for **STEMATHLON 2027 (Engineer Legends)** β€” *"From Human to Artificial Intelligence - Our Life in 2040"*.

## Architecture
- **Node 1 (`0x10`) β€” Solar House:** ESP32, INA226 (`0x40`), BH1750 (`0x23`), DHT22, OLED (`0x3C`), LM2596 buck, relay, WS2812B
- **Node 2 (`0x11`) β€” Battery Shed:** ESP32, INA226 (`0x41`), DHT22, OLED (`0x3C`), 12V 7Ah AGM battery, protection relay, WS2812B ring, buzzer
- **Node 3 (`0x12`) β€” Load House:** ESP32, INA226 (`0x42`), OLED (`0x3C`), 2-channel load shedding relays, WS2812B strip
- **Central Brain:** Raspberry Pi 5 running Mosquitto MQTT, InfluxDB 2.7, Grafana, Ollama (`llama3.1:8b`), and the Python AI Optimizer over WiFi AP `HELIOS-PI5` (`192.168.4.1`)

## Repository Structure
- `docs/` β€” Technical specifications, wiring diagrams, BOM, and test checklists
- `hardware/` β€” Schematics and electrical layouts
- `firmware/` β€” ESP32 firmware for Solar, Battery, and Load nodes
- `software/` β€” Raspberry Pi 5 Docker stack (`mosquitto`, `influxdb`, `grafana`, `ollama`)
- `ai-agent/` β€” Predictive 48h optimizer and natural-language AI agent
- `dashboard/` β€” Live telemetry and AI chat web interface
- `enclosures/` β€” 3D printable STL/STEP models
- `guides/` β€” Step-by-step assembly and demo guides
- `media/` β€” Competition A4 magazine page and presentation assets
- `testing/` β€” Verification procedures
