In this project you can check the temperature of two sensors on a webpage. One sensor (DHT11) is placed inside the birdhouse and another one (BMP280) outside.
The webpage is based on [Flask](https://flask.palletsprojects.com/en/1.1.x/), this is a lightweight web framework based on Python.
The two sensors are measured in a python script and the data is sent over to a html page.

If you visit `192.168.50.1:8080` you should see something like this:

![Temperature monitor webpage](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/blob/main/Temperature%20monitor.jpg)



