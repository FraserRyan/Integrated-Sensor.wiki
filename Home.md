Welcome to the Integrated-Sensor wiki!

This project was created to measure relevant water and ambient environmental conditions. It uses the ESP32S3 on a custom PCB. (not required)
<div align="center">
  <img src="https://github.com/user-attachments/assets/cefbe816-f7fa-48b2-8a3d-396ca63c6573" alt="CustomPCB" />
</div>


An equivalent devkit like this https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html would be a fine substitute.

This current implementation measures pH and Electrical conductivity to determine the ideal solution for plants or anything else. It then provides feedback with peristaltic pumps to the system to adjust the E.C. with water soluble fertilizer and pH with acid or base to be within the set range from the website https://roboticsensingproject.org/ It also measures ambient temperature and humidity and records all measurements on graphs on the website. The data can be exported as a CSV or visualized on the website.
It has been graphed separately on excel here:



Below is a 24 hour graph of the relevant parameters: at this time the sensor was in a garage in a bucket of tap water with 3 basil plants with well developed roots. Transient events like turning the device on and off could have triggered erratic pH readings or perhaps the change if the plants roots or temperature could have caused a true variance in pH. I hope to understand more about these trends by observing more data over time.

![24hourgraphs2025-04-24 064644](https://github.com/user-attachments/assets/7da55776-103a-4719-a296-c0a4915391ab)

 
# Improvements and analysis: 
- GPIO pins were not mapped ideally on the PCB, the USB to serial FTDI did not work. Strapping pins were mapped to LEDs and were pulled low accidentally GPIO 12-15 this means the gpios would alter the boot state and cause problem because they were not high or low like they should have been at the time of programmig. 
- There are two analog to digital converter channels and one of them is not reccommended to be used in tandem with wifi ADC channel 1. This is the channel I used for my on board analog input of pH and temperature, later I decided to use GPIO 5 and 6 which were not laid out for this purpose, they did provide more accurate measurements. 

[// ADD picture of basil in bucket connected to system]: #