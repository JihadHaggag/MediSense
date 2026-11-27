# Session 1 – Patient Room Monitoring

## Overview
This session focuses on monitoring the environmental conditions inside a hospital patient room using an ESP32 microcontroller and multiple sensors.

The system collects sensor readings and sends them through MQTT to the Node-RED dashboard for real-time monitoring.

## Hardware Components
- ESP32
- DHT22 – Temperature and Humidity Monitoring
- LDR – Light Intensity Monitoring
- PIR – Motion Detection
- MQ-2 – Gas Level Monitoring
- LED – Visual Alarm Indicator
- Buzzer – Audio Alarm Indicator

## System Features
- Real-time temperature and humidity monitoring.
- Light intensity monitoring.
- Motion detection inside the room.
- Gas level monitoring.
- Automatic alarm activation when temperature, humidity, or gas readings exceed the configured thresholds.
- LED and buzzer notifications when an alarm is active.
- Remote buzzer silencing through the Node-RED dashboard using MQTT.

## MQTT Communication
The ESP32 publishes sensor readings and alarm information using the following MQTT topics:

| Topic | Description |
|---|---|
| `medisense/room1/temperature` | Room temperature |
| `medisense/room1/humidity` | Room humidity |
| `medisense/room1/light` | Light intensity |
| `medisense/room1/motion` | Motion detection status |
| `medisense/room1/gas` | Gas sensor reading |
| `medisense/room1/alarm` | Alarm status |
| `medisense/room1/alarm_reason` | Alarm reason |
| `medisense/room1/alarm_control` | Remote buzzer control |

## System Architecture
Sensors → ESP32 → MQTT Broker → Node-RED Dashboard

## Simulation
The project was implemented and tested using the Wokwi online simulator.

## Wokwi Project
[Open Patient Room Monitoring Simulation](https://wokwi.com/projects/481579367457520641)

## Note
This session is an educational prototype. Sensor readings and alarm thresholds are intended for simulation and demonstration purposes, not clinical or safety-critical use. 
