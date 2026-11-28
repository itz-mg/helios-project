# HELIOS — Autonomous Energy Guardian

Tabletop neighborhood microgrid demonstrator built for **STEMATHLON 2027 (Engineer Legends)** — *"From Human to Artificial Intelligence - Our Life in 2040"*.

## System Architecture
- **Node 1 (`0x10`) — Solar House (`firmware/solar/solar.ino`):** ESP32 DevKit V1, INA226 (`0x40`), BH1750 (`0x23`), DHT22, OLED (`0x3C`), LM2596 buck converter, relay, WS2812B roof strip
- **Node 2 (`0x11`) — Battery Shed (`firmware/battery/battery.ino`):** ESP32 DevKit V1, INA226 (`0x41`), DHT22, OLED (`0x3C`), 12V 7Ah AGM battery, NC protection relay, WS2812B 12-LED ring, piezo buzzer
- **Node 3 (`0x12`) — Load House (`firmware/load/load.ino`):** ESP32 DevKit V1, INA226 (`0x42`), OLED (`0x3C`), 2-channel load shedding relays (Essential & Non-Essential), WS2812B window/porch strip
- **Pi 5 Base Station (`software/`, `ai-agent/`, `dashboard/`):** Raspberry Pi 5 running Mosquitto MQTT (`1883`), InfluxDB 2.7 (`8086`), Grafana (`3000`), Ollama `llama3.1:8b` (`11434`), and the FastAPI + AI Optimizer + Custom Web Dashboard (`8000`) over WiFi AP `HELIOS-PI5` (`192.168.4.1`)

## Quick Start
1. Flash each ESP32 node with its respective sketch under `firmware/` (Arduino IDE or `pio run -e solar -t upload`).
2. On the Raspberry Pi 5, run `cd software && docker compose up -d`.
3. Pull the local LLM model: `docker exec helios-ollama ollama pull llama3.1:8b`.
4. Open the HELIOS Judge Dashboard at `http://192.168.4.1:8000` (and Grafana at `http://192.168.4.1:3000`).
