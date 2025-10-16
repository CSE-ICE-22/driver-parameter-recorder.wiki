## Wi-Fi configuration
1. Turn on the module and your wi-fi router/hotspot.
2. Go to network list in wi-fi using any device that has wi-fi capability.
3. Choose 'ESP32_ConfigAP' and enter password '12345678'.
4. Then it opens a portal like this. Choose configure Wi-Fi and enter your Wi-Fi credentials and save.
<img width="696" height="390" alt="Screenshot 2025-08-18 120012" src="https://github.com/user-attachments/assets/fb1fdc35-db08-4bb4-b9a6-62a3516b57bf" />

<img width="696" height="1200" alt="Screenshot 2025-08-18 120101" src="https://github.com/user-attachments/assets/059f6f61-8428-4310-8a5a-12bbb530806e" />

5. You are connected !!!
6. Once connected to a network, it saves credentials in flash memory, so no need to enter same things again.

## Placing the device
1. On top of the device it shows X and Y directions. Place X direction as the forward.

## LED indicators
1. Blue LED - initiating Wi-Fi configuration. It goes off after device is connected.
2. Red LED - initiating GPS module. It goes off after initiation.
3. Yellow LED - saving data to SD card. It goes off after data is saved.
4. Green LED - sending HTTP request to backend to send SD card data to cloud. It goes off after data is sent successfully.
5. If one or more LEDs are not going off, they indicates an error of the device.
  * Blue - Not connected to a Wi-Fi yet
  * Yellow - SD card is not connected properly or any other error with SD card
  * Green - Data sending to cloud is failed/ Nothing to send to the cloud (empty SD card)/ Wi-fi disconnected

***

 