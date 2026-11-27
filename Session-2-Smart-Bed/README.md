# Session 2 – Smart Hospital Bed Monitoring

## Overview
This session focuses on monitoring hospital bed occupancy, patient-related movement, bed tilt, and nurse assistance requests using an ESP32 microcontroller and connected sensors.

The system sends monitoring data through MQTT to a centralized Node-RED dashboard.

## Hardware Components
- ESP32
- Load Cell – Weight Measurement
- HX711 – Load Cell Amplifier and Converter
- MPU6050 – Movement and Tilt Monitoring
- Push Button – Nurse Assistance Request
- LED – Assistance Request Indicator

## System Features
- Monitoring bed occupancy based on measured weight.
- Measuring the weight detected by the load cell.
- Detecting movement using the MPU6050 gyroscope.
- Monitoring bed tilt using the MPU6050 accelerometer.
- Sending nurse assistance requests through a physical push button.
- Displaying the assistance request status on the dashboard.
- Allowing the dashboard to acknowledge and clear an assistance request.
- Turning on the LED while an assistance request is active.

## MQTT Communication

| Topic | Description |
|---|---|
| `medisense/bed1/occupancy` | Bed occupancy status |
| `medisense/bed1/weight` | Measured weight |
| `medisense/bed1/help` | Nurse assistance request status |
| `medisense/bed1/help_response` | Dashboard response |
| `medisense/bed1/movement` | Movement detection status |
| `medisense/bed1/tilt` | Bed tilt status |

## System Architecture
Load Cell and MPU6050 → ESP32 → MQTT Broker → Node-RED Dashboard

## Simulation
The project was implemented and tested using the Wokwi online simulator.

## Wokwi Project
[Open Smart Hospital Bed Monitoring Simulation]([ADD_WOKWI_LINK_HERE](https://wokwi.com/projects/481730805222754305))

## Note
This is an educational prototype. Weight, movement, and tilt readings are intended for simulation and demonstration purposes and are not validated for clinical monitoring or patient safety decisions.
