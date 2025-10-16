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

* Whenever there is an error of sending data to cloud, it ends up with some unnecessary commas at the end of txt file. 
  * When reading file, I store it in a string and each row as a comma separated json object list. If there is unusual symbols or anything other than key-value pair in the file, it doesn't return error but adds another comma to string. That is the case and I had to fix that problem.
  * And also, if I disconnect power when system is running and collecting data, it puts garbage value into that string and when sending to cloud, shows an error of 'unexpected ending of json object'.
  * To solve this problem, first I analyze the SD card write function and I add a valid key to every object I write. Then after successfuly written, flush the buffer for newly add the next object. 
  * Then I checked json convertion function and removed nested while loop to carefully inserted json object list creation logic. If there is a line in the SDcard without valid attribute, It doesn't enter to the list(It means there was a power failure when entering the details). If there is a power failure while reading the file, it is okay because SDcard has all the data saved. 
  
<img width="752" height="300" alt="Screenshot 2025-09-06 121016" src="https://github.com/user-attachments/assets/67c55390-76d6-4b29-97f9-37a5e64c54f4" />

  * After successfully converting the list, sends to cloud and clear the file.
<img width="752" height="300" alt="Screenshot 2025-09-06 123012" src="https://github.com/user-attachments/assets/4d1a547d-bc73-45ee-ba47-670ad96f5462" />

  * When testing the device using bike, it generates a vibration by the motor, So gives a high noise value.
    * Place the device on a sponge to absorb some of the vibrations.

<img width="370" height="150" alt="Screenshot 2025-09-06 121016" src="https://github.com/user-attachments/assets/0cae705a-6812-4caa-a230-c830bf656873" />
<img width="370" height="150" alt="Screenshot 2025-09-06 121016" src="https://github.com/user-attachments/assets/083b1b6c-b8c2-4a36-8c1f-6706fa567813" />
