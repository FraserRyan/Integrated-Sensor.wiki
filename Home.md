# Integrated Sensor Wiki
- Here you will find all the information about this real time sensor project created to measure and adjust water conditions. It uses the ESP32-S3-Mini-1 on a custom PCB.

# Populated PCB
![20250329-807A7391](https://github.com/user-attachments/assets/8f6e7327-5ab0-4a35-aad9-3b3d55681430)
- These are the boards after reflow and rework. All 5 boards worked.
# Altium layout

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

# Related projects
- Thank you Robert Fernec for the awesome ESP32 tutorial I used to lay out the MCU and peripherals. I highly recommend his tutorials. 
https://www.youtube.com/watch?v=KWIzhbQaZZk


[// ADD related projects or future goals]: #
[// ADD example pH EC recommendations for basil or explanations for people who may not know]: #
[// Add PCB layout files]: #
[// <div align="center">
  <img src="https://github.com/user-attachments/assets/87063204-76df-451c-9301-15f16cccaab8" alt="Populated PCB" />
</div>]: #
