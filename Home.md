# Integrated Sensor Wiki
- Here you will find all the information about this real time sensor project created to measure and adjust water conditions. It uses the ESP32-S3-Mini-1 on a custom PCB.

# Populated PCB
![20250329-807A7391](https://github.com/user-attachments/assets/8f6e7327-5ab0-4a35-aad9-3b3d55681430)
- These are the boards after reflow and rework. All 5 boards worked.
# Altium PCB layout

<div align="center">
  <img src="https://github.com/user-attachments/assets/cefbe816-f7fa-48b2-8a3d-396ca63c6573" alt="CustomPCB" />
</div>

# DIY Assembly

<div align="center">
  <img src="https://github.com/user-attachments/assets/77db5f8a-0313-4c0f-91e7-ffec16dc82b5" alt = "PCB with SOLDERPASTE" />
</div>

- This is the bare board I received from JLCPCB after stenciling the solder paste before placing the 200+ components.




An equivalent devkit like this https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/index.html would be a functional substitute.

- This implementation measures pH and conductivity to create the ideal solution for plants or anything else. It then provides feedback with peristaltic pumps to the system to adjust the fertilizer level and pH with acid or base to be within the set range from the website https://roboticsensingproject.org/ It also measures ambient temperature and humidity and records all measurements on graphs on the website. The data can be exported as a CSV or visualized on the website.
It has been graphed separately on excel here:

- 24 hour graph of the relevant parameters: at this time the sensor was in a garage in a bucket of tap water with 3 basil plants with well developed roots. Transient events like turning the device on and off could have triggered erratic pH readings or perhaps the change if the plants roots or temperature could have caused a true variance in pH. I hope to understand more about these trends by observing more data over time.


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
- The system is safe and can keep plants like this alive and well. 
- A pump is used to circulate the water so it can be mixed and measured accurately.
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
## Hardware 
- GPIO pins were not mapped ideally on the PCB, the USB to serial FTDI did not work. Strapping pins were mapped to LEDs and were pulled low accidentally GPIO 12-15 this means the GPIOs would alter the boot state and cause problem because they were not high or low like they should have been at the time of programming. 
- There are two analog to digital converter channels and one of them is not recommended to be used in tandem with WIFI ADC channel 1. This is the channel I used for my on board analog input of pH and temperature, later I decided to use GPIO 5 and 6 which were not laid out for this purpose, they did provide more accurate measurements. 
- This is a 4 layer board with lots of ground pour, I used thermal relief but underestimated the ground pours influence when performing rework or installing components. This meant significant amount of heat needed to be applied to add or rework delicate components like the USBC connector. Less ground pour or more thermal relief is highly important.
- I followed a reference video below for the MCU but laid out many parts of the board on my own, next time I will order the reference design board before altering the design to have a good baseline and understanding of the MCU, peripherals, software, bring up, and USB to serial convertor. This would have been a big advantage but I thought did not have the time or money. Overall this could have improved the money I spent on the rest of the board because entire peripherals not functioning required hours of rework and debugging to overall abandon and use off the shelf CP2102 USB to serial convertor instead.
- The FTDI came up on the device manager but was unable to communicate with the MCU. My reworks made it hard to get to the issue before switching to the CP2102.
- This was a reliable programmer and I should have focused on making the design more modular supporting external components more if internal components failed.
https://www.amazon.com/HiLetgo-CP2102-Converter-Adapter-Downloader/dp/B00LODGRV8
- Other USB connectors could have been better, I could have used Mini USB or Micro USB which are strong and have fewer pins than the USB-C whose pins pitch was very small.
- When I stenciled the boards I spent 14 hours in one go laying out all 200+ components on each board. I placed the smallest passive components first and moved onto the bigger components progressively. This meant the MCU was placed last. The Solder paste was so dry and crumbly the reflow was very bad for the MCU and I had to rework most of them before they worked.  
- TPLinks were used to increase 2.4GHz signal strength to the device so it could work outdoors reliably.
- The external dipole antenna had higher RSSI than the on board PCB from -63dBm to -70dBm. The connector is a W.FL connector by Hirose MHF3 or IPEX3 or MHFIII Adafruit is one of the few vendors I found with this adapter cable. This is 1mm larger than the common U.FL connector, they will not work interchangeably. These WIFI connectors have a limited number of mating cycles so they should not be connected and disconnected frequently.
https://www.adafruit.com/product/945
https://www.adafruit.com/product/5444
- It was great I got a mix of MCUs with on board PCBs and external adapters so I did not have to rely on the connectors to begin connecting to WIFI and testing code.

## Software
- The ESP32 has two cores and uses an RTOS. I implementing tasks to handle the display and read sensors in parallel. Occasionally the tasks would conflict and the LCD would become corrupted. I opted to clean the function calls and revert to one loop and core running all tasks and used global variables and parameters to store sensor values which were passed to the display function. The tasks are more optimal and allow the user to control priority and offer much more flexibility.
- Preprocessor Directives like #IFDEF were sometimes used backwards and many of the directives were overly defined or not optimized.
- Debugging Serial print statements make the code slower but make debugging much easier. Reliable preprocessor Directives would have made this much easier to toggle on and off when compiling. 
- PlatformIO and the Arduino Framework were used to make this project. The ESP-IDF would be more optimal but not all libraries have been adapted and I was not familiar with ESP-IDF.
- The sensor values are sent according to an interval time. If the values are the same for a period two periods of time it may not be necessary to send this data because the values could be interpolated.

# 3D printing
I used my Ender 3 to print many prototypes I designed in Fusion 360.

<div align="center">
  <img src="https://github.com/user-attachments/assets/f70208ca-547e-4f1b-9ab5-39163c1605a8" alt="3D Printer" />
</div>

# Related projects
- Thank you Robert Fernec for the awesome ESP32 tutorial I used to lay out the MCU and peripherals. I highly recommend his tutorials. 
https://www.youtube.com/watch?v=KWIzhbQaZZk


[// ADD related projects or future goals]: #
[// ADD example pH EC recommendations for basil or explanations for people who may not know]: #
[// Add PCB layout files]: #
[// <div align="center">
  <img src="https://github.com/user-attachments/assets/87063204-76df-451c-9301-15f16cccaab8" alt="Populated PCB" />
</div>]: #
