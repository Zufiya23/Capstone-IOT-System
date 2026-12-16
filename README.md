# Smart Room Monitor - IoT Capstone

## Overview
This project monitors room temperature and humidity using an ESP32 and DHT22 sensor. Data is sent to a dashboard using MQTT. The dashboard can also turn an LED ON/OFF remotely.

## System Architecture
ESP32 + DHT22 -> MQTT Broker (HiveMQ) -> Web Dashboard
Web Dashboard -> MQTT Broker -> ESP32 LED

## Hardware Used (Simulated in Wokwi)
- ESP32 DevKit
- DHT22 Sensor (GPIO 4)
- LED (GPIO 2)

## How It Works
1. ESP32 reads temperature and humidity from DHT22 every 10 seconds.
2. Data is published to MQTT topic `iot/capstone/sensor` as JSON.
3. Dashboard subscribes to the topic and shows live values.
4. Dashboard publishes `ON` / `OFF` to `iot/capstone/led` topic.
5. ESP32 subscribes to the LED topic and controls the LED.

## Power Saving
Used `millis()` instead of `delay()` for non-blocking timing. Data is sent only every 10 seconds to save power.

## Reliability
If WiFi or MQTT disconnects, the device automatically reconnects using the `reconnect()` function.

## Secrets Management
WiFi credentials are not hardcoded in the main code for the real hardware version. They are stored in `secrets.h` which is added to `.gitignore`. Only `secrets.h.example` is uploaded.

## How to Run (Simulation)
1. Open Wokwi project and press Start Simulation.
2. Open `dashboard/index.html` in Chrome.
3. Change DHT22 temperature slider in Wokwi.
4. Dashboard updates in 10 seconds.
5. Click LED ON/OFF on dashboard to control LED in Wokwi.

## Topics
- Sensor Data: `iot/capstone/sensor`
- LED Control: `iot/capstone/led`
