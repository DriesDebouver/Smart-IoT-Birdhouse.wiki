# Welcome to the Smart-IoT-Birdhouse wiki!

In this project we make a birdhouse with a camera that records video's when motion is detected inside.
Video's are saved on a ownCloud storage server running on the Raspberry Pi.
You can check the temperature and humidity inside the birdhouse and the temperature outside of the birdhouse.
You can do this on a webpage with the help of two sensors.
The Raspberry Pi has a battery and solar panel so it doesn't need power.
The Raspberry Pi is configured as a acces point/gateway so it doesn't need a internet connection but serves as a network to connect with.
When you come near the birdhouse with a device you can connect on the network, go on the ip address from the Raspberry Pi and acces the videos in the cloud.
**At the end of this Wiki there is a tutorial on how to install this complete birdhouse with the help of a bash script.**

## Parts
- Raspberry Pi 4 with Raspberry Pi OS (previously called Raspbian)
- Raspberry Pi NoIR Camera V2 (8MP)
- PIR motion sensor (HC-SR501)
- BMP280 & DHT11 temperature sensors
- PiJuice HAT with 1820, 5000, 10.000 or 12.000 mAh battery
- PiJuice Solar Panel 6, 12, 22 or 40 Watt

[More information about the parts](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Parts)

## Schematic
Connecting the Raspberry Pi camera module, PIR motion sensor, DHT11 sensor, BMP280 sensors and a example of a birdhouse.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Schematic)

## Python program
Explanation about the Python program that detects motion and records videos.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Python-program)

## Temperature monitor
Explanation about the temperature monitor webserver with two temperature sensors.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Temperature-monitor)

# Installation
### File sharing
Explanation about ownCloud and the instructions to install the ownCloud server.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/File-sharing)

### Temperature webserver
Explanation about how to install a webserver that shows you the temperature

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Temperature-webserver)

### WiFi acces point
Explanation about the WiFi acces point and how to make one.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/WiFi-acces-point)

### Script
Instructions to install everything with a script.

[Click here](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki/Script)
