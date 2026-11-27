# MediSense – Smart Hospital Monitoring & Management System

## Project Overview
MediSense is an IoT-based Smart Hospital Monitoring and Management System designed to monitor patient rooms, hospital beds, and medical storage conditions through connected sensors and a centralized dashboard.

The system uses ESP32 microcontrollers, MQTT communication, and Node-RED to collect, transmit, and visualize real-time monitoring data.

## Project Sessions

### 1. Patient Room Monitoring
Monitors room temperature, humidity, light intensity, motion, and gas levels using:
- DHT22
- LDR
- PIR Motion Sensor
- MQ-2 Gas Sensor


### 2. Smart Hospital Bed Monitoring
Monitors bed occupancy, weight, movement, and tilt, and provides a nurse assistance request feature using:
- Load Cell and HX711
- MPU6050
- Push Button
- LED


### 3. Medical Storage Monitoring
Monitors storage temperature and door status, with an alarm system and remote door control using:
- DS18B20 Temperature Sensor
- Servo Motor
- LCD Display
- Buzzer
- Push Button

## Technologies Used
- ESP32
- Arduino C++
- Wokwi Simulator
- MQTT Protocol
- Node-RED Dashboard

## System Architecture
Sensors → ESP32 → MQTT Broker → Node-RED → Centralized Dashboard

## Future Improvements
- Integration of patient vital-sign monitoring.
- Expansion to multiple hospital rooms and beds.
- Additional monitoring and automation features.

## Project Note
This project is an educational prototype developed as an IoT course final project. The simulations demonstrate the proposed monitoring and communication concepts.

## Team Project
Developed as part of an IoT course final project.
