1. Download the included **Birdhouse.zip** file and extract it in the `/home/pi` folder on your Raspberry Pi.
2. Open a command line interface and type: **`sudo chmod 777 installationscript.sh`**
3. Run the installation script by typing: **`sudo ./installationscript.sh`** and wait a very long time... The Raspberry will reboot automatically and will now have a static ip-address wich is `192.168.50.1`
4. Search for available WiFi networks on your computer and connect to the Raspberry Pi network called **`WildLifeCamera`** with password **`WildLifeCamera`**.
5. Go to http://192.168.50.1/owncloud and you will see this:

![ownCloud first login](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/blob/main/Owncloud%20first%20login.PNG)

6. First choose a **Username** and **Password** for your account and then choose **SQLite** and don't touch anything else.
7. Click on **Finish installation**. This will take a while but that is normal.
8. If everything went right you are now in your ownCloud server:

![ownCloud homepage](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/blob/main/Owncloud%20homepage.jpg)

9. Click on the right side on your username and choose **Settings**.
10. On your left side under **Admin** choose **Storage**.
11. Choose a **Folder name**, pick "local" at **External storage** and at **Configuration** typ: **/home/pi/Birdhouse/videos**:

![ownCloud local storage](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/blob/main/Owncloud%20local%20storage.PNG)

12. Go back to the ownCloud homepage and you will have your new folder where al your video's will be saved and synchronized.
13. If you want to see the temperature monitor you need to visit: http://192.168.50.1:8080

[Back to home](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/wiki)