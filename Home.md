# Integrated Sensor Wiki
- Here you will find all the information about this real time sensor project!
- This project was created to measure relevant water and ambient environmental conditions. It uses the ESP32S3 on a custom PCB. (not required)
<div align="center">
  <img src="https://github.com/user-attachments/assets/cefbe816-f7fa-48b2-8a3d-396ca63c6573" alt="CustomPCB" />
</div>


An equivalent devkit like this https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html would be a fine substitute.

- This implementation measures pH and conductivity to create the ideal solution for plants or anything else. It then provides feedback with peristaltic pumps to the system to adjust the fertilizer level and pH with acid or base to be within the set range from the website https://roboticsensingproject.org/ It also measures ambient temperature and humidity and records all measurements on graphs on the website. The data can be exported as a CSV or visualized on the website.
It has been graphed separately on excel here:

- Below is a 24 hour graph of the relevant parameters: at this time the sensor was in a garage in a bucket of tap water with 3 basil plants with well developed roots. Transient events like turning the device on and off could have triggered erratic pH readings or perhaps the change if the plants roots or temperature could have caused a true variance in pH. I hope to understand more about these trends by observing more data over time.


<div align="center">
  <img src="https://github.com/user-attachments/assets/7da55776-103a-4719-a296-c0a4915391ab" alt="24 Hour Graphs" />
</div>
 

# Waterproofing Hardware
<div align="center">
  <img src="https://github.com/user-attachments/assets/f9012133-a5c5-4e14-acfb-26972537a012" alt="Basil in System" />
</div>

- I put the electronics in a junction box so they could withstand the environment. I used conduit with cotton balls to make a crude filter to the outside environment, the humidity inside the box is still high.

https://www.amazon.com/QILIPSU-Stainless-285x195x130mm-Waterproof-Electrical/dp/B08B5QN2LS
# Hydroponic Victims
- As a proof of concept I used basil in a 5 gallon bucket to demonstrate the system dosing and see if it would be safe for real plants.
<div align="center">
  <img src="https://github.com/user-attachments/assets/0ae3887c-79bc-4a3a-949e-2768e1589ec5" alt="Basil in System" />
</div>

# Cost
- The cost of the project mainly consists of the custom PCBs and high accuracy sensors.
 
| Quantity | Description                        | Price   | Shipping | Total    | Link                                                                                   |
|----------|------------------------------------|---------|----------|----------|----------------------------------------------------------------------------------------|
| 1        | Bare PCBs + Stencil             | 18.41   | 33.65    | $52.06   | [JLCPCB](https://jlcpcb.com/user-center/orderDetails/)                                 |
| 1        | Mini Conductivity Kit              | 179.99  | 10.95    | $190.94  | [Atlas Scientific](https://atlas-scientific.com/kits/mini-conductivity-k-1-0-kit/)     |
| 1        | Components for PCB                 | 185.82  | 6.99     | $192.81  | [DigiKey](https://www.digikey.com/OrderHistory/ReviewOrder/9910000352593640)           |
| 1        | Junction Box for Electronics       | 24.99   | 0.00     | $24.99   | [Amazon](https://www.amazon.com/QILIPSU-Stainless-285x195x130mm-Waterproof-Electrical/dp/B08B5QN2LS) |
| 1        | Gravity Analog pH Kit              | 72.99   | 10.95    | $83.94   | [Atlas Scientific](https://atlas-scientific.com/kits/surveyor-analog-ph-kit/)          |
| 1        | Gravity Analog Temperature Kit     | 38.99   | 0.00     | $38.99   | [Atlas Scientific](https://atlas-scientific.com/kits/surveyor-rtd-analog-kit/#)        |
| 3        | Peristaltic Pumps               | 102.99  | 13.40    | $349.17  | [Atlas Scientific](https://atlas-scientific.com/kits/ezo-pmp-kit/)                     |
|          | **Total**                          |         |          | **$932.90** |                                                                                        |




# Improvements and Analysis 
- GPIO pins were not mapped ideally on the PCB, the USB to serial FTDI did not work. Strapping pins were mapped to LEDs and were pulled low accidentally GPIO 12-15 this means the GPIOs would alter the boot state and cause problem because they were not high or low like they should have been at the time of programming. 
- There are two analog to digital converter channels and one of them is not recommended to be used in tandem with WIFI ADC channel 1. This is the channel I used for my on board analog input of pH and temperature, later I decided to use GPIO 5 and 6 which were not laid out for this purpose, they did provide more accurate measurements. 
- This is a 4 layer board with lots of ground pour, I used thermal relief but underestimated the ground pours influence when performing rework or installing components. This meant significant amount of heat needed to be applied to add or rework delicate components like the USBC connector. Less ground pour or more thermal relief is highly important.
- I followed a reference video below for the MCU but laid out many parts of the board on my own, next time I would have ordered the reference design board before altering the design to have a good reference and understanding of the MCU and peripherals software bring up and USB to serial convertor. This would have been a big advantage but I thought did not have the time or money. Overall this could have improved the money I spent on the rest of the board because entire peripherals not functioning required hours of rework and debugging to overall abandon and use off the shelf USB to serial convertor.
This was a reliable programmer and I should have focused on making the design more modular supporting external components more if internal components failed.

https://www.amazon.com/HiLetgo-CP2102-Converter-Adapter-Downloader/dp/B00LODGRV8
# Related projects
- Thank you Robert Fernec for the awesome ESP32 tutorial I used to lay out the MCU and peripherals. I highly recommend his tutorials. 
https://www.youtube.com/watch?v=KWIzhbQaZZk


[// ADD related projects or future goals]: #