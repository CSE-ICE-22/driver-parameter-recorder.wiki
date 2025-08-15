* Accelerometer showing much noise
  * Add kalman filter with effective parameter values for better noise reduction.
    
    Plotter graph for raw and filtered acceleration values
    
<img width="1100" height="400" alt="Screenshot 2025-08-15 082004" src="https://github.com/user-attachments/assets/207ec9c4-b2fb-4ad9-9001-a3fb94c0fa03" />
<img width="1100" height="400" alt="Screenshot 2025-08-15 081750" src="https://github.com/user-attachments/assets/58033bf5-0041-4157-9b0f-fe6a31d30e81" />

* GPS sensor initialization time is longer than 15min
  * Power up GPS in an open area as much as possible

* Accelerometer always showing gravity pull at the down direction
  * Using both gyro and accelerometer data, find the down direction & subtract 9.8124 ms