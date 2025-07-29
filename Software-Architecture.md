## Overview

The ESP32 firmware operates in a modular fashion to acquire data from sensors, format and store it locally, and periodically upload the stored data to a remote cloud service for analysis. The cloud platform hosts a backend that stores, analyzes, and exposes processed results to a front-end web application.

![Software Architecture](https://github.com/user-attachments/assets/2e663ec4-4909-4297-8ce0-2fc945a937ed)

## Core Functional Modules

1. Sensor Acquisition Layer
* MPU6050 Handler:
  * Initializes I2C communication
  * Reads raw acceleration values (X, Y, Z axes)
  * Converts them to m/s² units
* GPS Handler:
  * Listens to NMEA sentences over UART
  * Extracts time, speed, latitude, and longitude using TinyGPS++

2. Data Logging Layer
* Formats acquired sensor data as structured CSV entries
* Appends entries to log.txt on SD card
* Manages file handling and error checking

3. Cloud Upload Layer
* Periodically wakes up via Ticker or timer interrupt
* Opens SD log file and reads unsent data
* Establishes HTTP connection using WiFiClient or HTTPClient
* Sends data via HTTP POST to cloud endpoint
* Deletes or flags sent logs to avoid duplication

4. Cloud Backend
* Receives HTTP POST payloads (CSV/JSON)
* Stores entries in a database (e.g., Firebase Firestore / MySQL)
* Runs background analytics (e.g., speed violations, impact detection)

5. User Access Layer
* Hosts a RESTful API or Firebase-hosted web app
* Displays data like:
  * Route map with GPS path
  * Speed over time
  * Harsh braking/acceleration events
* Accepts user queries by vehicle ID, date, or location

## Timing and Scheduling

Task | Frequency
-- | --
Sensor data sampling | Every 500 ms – 1 s
SD card logging | Immediately after reading
Cloud upload | Every 5–10 minutes (configurable)
