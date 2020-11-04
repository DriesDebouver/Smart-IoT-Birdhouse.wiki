The Python program is called `pythonscript.py`

When a bird enters the birdhouse the infrared motion sensor will pick up motion and the camera will start a recording until there is no more motion. If there is motion longer then 5 minutes the camera will stop recording and begin again. That way the videos will be maximum 5 minutes long.
The videos are saved in the folder `/home/pi/Birdhouse/videos` and in the ownCloud cloud storage server.
The python program will run continuously on the Raspberry Pi and will run on start-up.

[Back to home](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki)