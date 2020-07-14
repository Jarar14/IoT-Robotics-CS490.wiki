# Introduction
For the ICP 9, we had to integrate Node-red on Raspberry pi and perform some of the task we previously performed using Arduino.

# Team Members
* [Jarar Bangash](https://github.com/Jarar14/IoT-Robotics-CS490)
* [Emmanuel Lagamon](https://github.com/Exl111/ECE5590)
* [Sushant Acharya](https://github.com/ayrahca007/cs-490-IoT)
* [Anshit Saxena](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020)

# Objectives
* Connect raspberry pi to a LED and turn it on and off through node-red.
* Adjust the above so that a tactile button turns on and off the LED.
* Connect a temperature sensor to the raspberry pi and display result.
* Tweet the result through raspberry pi

# Process
Since we already had raspberry pi set up, we just had to install node-red on it. We also installed the raspberry pi gpio nodes from the node red palette. We set up the circuit board as shown in the lecture and designed the flow similarly as well. When deployed, we injected on to turn on the LED and off to turn it off.

## Node-Red Setup for LED
![](https://i.ibb.co/LdGsTmN/Untitled.png)

Firstly we connected an LED and button to the Raspberry pi through a breadboard, enabling us to turn on and off the LED through Node Red, and if it was turned on through Node red, then we could hold the button down to turn the LED off. This allows for easy control of the LED, and any part we can attach to the breadboard in the same way. 

For the second part we interfaced a DHT temperature and humidity sensor with Raspberry Pi. First, we displayed the result directly into the node-red dashboard and then directly to twitter through the node-red as well.

## LED Button Setup
![](https://lh3.googleusercontent.com/oyqcXwmo2YVnR-Per8qyZQTiOgMn74z_NYXkVRDWEMXdelixCxTiaFUA-2AUoJRfatM2vPcAmVCxUiCW8rC9NbYzaEKdJ4gV4jmin8YuukHFMNMgbhrgOkK_V0FxwBl1GS4oHebxIUZG6ehZgsFkNJX63Gtg5_mj9Zw1ih3s4PYT3nWwZC8DsQEu8K4vEAydVK9TLk3aNQcyN-QUjnejBI2UfsMcD0kOCdNIeD_z9k_CXxduujCFcbmHkqRfepxy_MCAIZn8p9PXyG29le2rKS-rQuzgpVbBtYcw8PSdFBQ8sK8ydA0_GvSzRQcyx5FME4WxiKVIhi7kbafkgNRuoHWyXhC9qoCAM93E_2tLT8EEWiEOKz9shyCCcu6n4fahZsqNYnIqeWVfzbnjkZaie-KSCeCQvxZwYGvBIfQ4ZmRWvSnu8RSBagXuX8c_Uy9DHlQYGu_ucAzH6OS1ajUJ2CD3qF2EZMPcVDn5Fm1mPbgxqPnYlXV2oLPHgeoz5ErNi8ivkBPNOxEgv5FZt2qEfAXsDwYTuBUGw_RKVmaWo8DKl-3_KDHcRfqn-Q5CtMpv3s4H3nIZs7xYi_BGXkvZbvrCCE1hC6CpLZPshqjIEX1NVEG9ues_hhtS7h-NH-QPfuORMqKYcNjbGCAM55aIrtONUMnyQl6qOl96CzIjJgDWc9mKIuWF6wprJzr1p00=w493-h657-no?authuser=0
)

## Circuit Setup
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_195402.jpg)


## Node-Red setup for DHT
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194942.jpg)

## Dashboard
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194920.jpg)

## Node-Red setup for Twitter
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194953.jpg)

## Twitter Screenshot
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/twitter%20screenshot.png)


 

# Video Link
https://youtu.be/DuZ3IZcXk54


