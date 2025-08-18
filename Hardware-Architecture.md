The hardware architecture is built around the ESP32 microcontroller, which coordinates the collection, storage, and transmission of vehicle and driver behavior data. The system uses three primary modules:

* MPU6050: Captures 3-axis acceleration and rotational movement

* GPS Module (e.g., NEO-6M): Provides vehicle location, time, and speed

* Micro SD Card Module: Stores data locally before uploading to the cloud

<img width="1242" height="662" alt="Hardware Architecture" src="https://github.com/user-attachments/assets/d824ad03-c622-47fa-b6bf-1f08c8ab85db" />

## Pin Mapping 

ESP32 Pin | Connected Module | Function
-- | -- | --
GPIO22 | MPU6050 | I2C SDA
GPIO21 | MPU6050 | I2C SCL
GPIO16 | GPS RX | UART TX
GPIO17 | GPS TX | UART RX
GPIO5 | MicroSD Module | CS
GPIO12 | MicroSD Module | MISO
GPIO13 | MicroSD Module | MOSI
GPIO14 | MicroSD Module | SCK
