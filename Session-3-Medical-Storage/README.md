# Session 3 – Medical Storage Monitoring

## Overview
This session focuses on monitoring medical storage conditions, including temperature and door status, using an ESP32 microcontroller and connected components.

The system detects abnormal temperature conditions and doors left open for an extended period. Monitoring data and alarm notifications are sent through MQTT to the Node-RED dashboard.

## Hardware Components
- ESP32
- DS18B20 – Temperature Sensor
- SG90 Servo Motor – Door Control
- I2C LCD – Local Status Display
- Buzzer – Audio Alarm
- Push Button – Manual Door Control

## System Features
- Real-time medical storage temperature monitoring.
- Monitoring storage door status.
- Detecting temperatures outside the configured range.
- Detecting when the storage door remains open for more than five minutes.
- Activating an alarm when abnormal conditions are detected.
- Displaying temperature, door status, and alarm information on the LCD.
- Allowing manual door control using a push button.
- Supporting remote door closing through the Node-RED dashboard.

## Configured Thresholds
- Minimum temperature: 2°C
- Maximum temperature: 25°C
- Door-open alarm delay: 5 minutes

These values are demonstration settings for this prototype and should not be considered validated medical storage requirements.

## MQTT Communication

| Topic | Description |
|---|---|
| `medisense/storage/temperature` | Storage temperature |
| `medisense/storage/door` | Door status |
| `medisense/storage/alarm` | Alarm status |
| `medisense/storage/alarm_reason` | Alarm reason |
| `medisense/storage/door_control` | Remote door control |

## System Architecture
DS18B20 and Door Control Components → ESP32 → MQTT Broker → Node-RED Dashboard

## Simulation
The project was implemented and tested using the Wokwi online simulator.

## Wokwi Project
[Open Medical Storage Monitoring Simulation]([ADD_WOKWI_LINK_HERE](https://wokwi.com/projects/481803144218346497))

## Note
This is an educational prototype. The configured temperature thresholds are for simulation purposes only and must not be used as actual medical storage guidelines.
