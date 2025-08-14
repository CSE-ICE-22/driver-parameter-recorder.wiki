* Accelerometer showing much noise
  * Add kalman filter with effective parameter values for better noise reduction.

* GPS sensor initialization time is longer than 15min
  * Power up GPS in an open area as much as possible

* Accelerometer always showing gravity pull at the down direction
  * Using both gyro and accelerometer data, find the down direction & subtract 9.8124 ms