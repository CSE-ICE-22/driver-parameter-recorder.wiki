* Accelerometer showing much noise
  * Add kalman filter with effective parameter values for better noise reduction.
    
    Plotter graph for raw and filtered acceleration values
    
<img width="1100" height="400" alt="Screenshot 2025-08-15 082004" src="https://github.com/user-attachments/assets/207ec9c4-b2fb-4ad9-9001-a3fb94c0fa03" />
<img width="1100" height="400" alt="Screenshot 2025-08-15 081750" src="https://github.com/user-attachments/assets/58033bf5-0041-4157-9b0f-fe6a31d30e81" />

* GPS module initialization time is longer than 15min
  * Power up GPS in an open area as much as possible

* GPS module shows garbage values before initialize
  * Used if statement to check date whether not equal to '2000-0-0' and save to SD

* Accelerometer always showing gravity pull at the down direction (big issue)
  * Using both gyro and accelerometer data, find the down direction & subtract 9.8124 ms
<img width="1100" height="400" alt="Gravitational contribution removed" src="https://github.com/user-attachments/assets/5002b064-1f47-4d2b-8bca-76ebea3bcd1f" />

* Whenever there is an error of sending data to cloud, it ends up with some unnecessary commas at the end of txt file. So that doesn't convert to json object properly.
  * dfr
