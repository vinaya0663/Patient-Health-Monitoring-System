# Patient Health Monitoring System

This ESP32-based project measures room temperature and humidity, body temperature, heart rate (BPM), and blood oxygen saturation (SpO2). It serves the readings through a web interface hosted on the ESP32, accessible to devices on the same Wi-Fi network.

## Components

The system uses an ESP32 development board with a DHT11 for room temperature and humidity, a DS18B20 for body temperature, and a MAX30100 for heart rate and SpO2.

## Project files

The firmware is in [main.ino](Patient-Health-Monitoring-System/main.ino). For hardware, libraries, wiring and setup, see the [project README](Patient-Health-Monitoring-System/README.md). The [license](Patient-Health-Monitoring-System/LICENSE) is included with the project.
