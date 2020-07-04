## ICP 2 - ESP8266 Wifi Module

**Description**

In this project, I used an ESP-8266 wifi module to connect my sensor readings to the internet, in order to display them on a PC or mobile device in real time.

Team: Jarar, Sushant, Anshit, Emmanuel

Equipment:
* Arduino Uno
* Breadboard and wires
* ESP8266 Wifi Module
* Light sensor (3-pin)
* DH22 Temperature and Humidity Sensor

**Learnings From This Lesson**

This was an extremely informative, yet error-filled, experiment. Using this experience is very useful as it enables us to expand our Arduino's capabilities to IoT, online web information and even peer-to-peer communication between Arduinos. 

**Issues With This Lab**

While this experiment appeared to be simple in execution, it turned out to carry a lot of hitches. The process was simple: connect the wifi module to the Arduino, connect the sensors, read the sensor data, set up the wifi module to send the data to Thingspeak servers, and view the data online. However, though every other part of the puzzle was completed in quick time, the wifi module simply refused to cooperate. Either the code wasn't set up properly, or it was resetting too quickly, or the Arduino wasn't communicating through TX/RX, or the wifi module itself couldn't connect to the serial monitor data. Thankfully, all of those issues were resolved and the final results were as expected: easy, quick viewing of sensor data, at any time from any place

**Screenshots**

Thingspeak Graph Data on Thingspeak website

![](https://raw.githubusercontent.com/Jarar14/IoT-Robotics-CS490/master/ICP%202/Thingspeak%20Results%20on%20Site.png)

Thingspeak Graph Data on third-party phone app (ThingShow on Android)

![](https://raw.githubusercontent.com/Jarar14/IoT-Robotics-CS490/master/ICP%202/Thingspeak%20Results%20Mobile.jpg)

