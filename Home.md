Welcome to the Integrated-Sensor wiki!

This project was created to measure relevant water and ambient environmental conditions. It uses the ESP32S3 on a custom PCB. (not required)
![CustomPCB](https://github.com/user-attachments/assets/cefbe816-f7fa-48b2-8a3d-396ca63c6573)

An equivalent devkit like this https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html would be a fine substitute.

This current implementation measures pH and Electrical conductivity to determine the ideal solution for plants, it then provides feedback with peristaltic pumps to the system to adjust the pH and E.C. to be within the set range from the website https://roboticsensingproject.org/ It also measures 

ambient temperature and humidity and records all measurements on graphs on the website.
 