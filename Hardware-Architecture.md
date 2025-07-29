The hardware architecture is built around the ESP32 microcontroller, which coordinates the collection, storage, and transmission of vehicle and driver behavior data. The system uses three primary modules:

* MPU6050: Captures 3-axis acceleration and rotational movement

* GPS Module (e.g., NEO-6M): Provides vehicle location, time, and speed

* Micro SD Card Module: Stores data locally before uploading to the cloud

![Hardware Architecture](https://github.com/user-attachments/assets/09c70963-b17d-4be2-b696-9667981738e6)

## Pin Mapping 

ESP32 Pin | Connected Module | Function
-- | -- | --
GPIO21 | MPU6050 | I2C SDA
GPIO22 | MPU6050 | I2C SCL
GPIO16 | GPS RX | UART TX
GPIO17 | GPS TX | UART RX
