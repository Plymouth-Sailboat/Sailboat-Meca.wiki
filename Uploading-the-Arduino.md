# Introduction
This part uses the code from the github repository [Arduino Interface](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface). We will direclty work with the source codes (since you will probably need to change it to match your sailboat). But already available HEX files can be downloaded directly from the [Releases](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/releases) of the repository. **Please consider** that the HEX files are made for our sailboats.

Before we begin, please either clone the repository using Git, or download the source code in the [Releases](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/releases).

You should end up with a folder structure as such : 

**AutonomousSailboat/**  
|--binaries/  
|--libraries/  
___|--Actuators/  
___|--Adafruit_GPS_Library/  
___|--...  

The main folder _**AutonomousSailboat**_ contain the project file .ino and the different control C++ files.  
The **binaries** folder contain the HEX files of the corresponding source code.  
The **libraries** folder contain all the Arduino Libraries that are used in the Sailboat. Most of them are custom made, but some are third-parties libraries. If you are to share these codes, please don't forget to mention the credits for the libraries. (The license is normally available in each of the libraries). If you want more details on the libraries follow [this link](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries).

The libraries folder is the most important part of this project. Mainly the library _**Sailboat**_ contains the Sailboat object, to which all the sensors, modules and actuators are attached (software-wise). That folder also contains the file config-Sailboat.h to modify the hardware structure of the sailboat (attach pin numbers to actual sensor pins). But first we will go through the steps of uploading the code to the Arduino.

# Uploading to the Arduino
To do this, you will need the [Arduino IDE](https://www.arduino.cc/en/Main/Software). As of the writing of this wiki, the version is Arduino 1.8.9. The examples will be shown using Arduino 1.8.8 on Windows which should not be dissimilar to other versions. **For linux users**, please refrain from installing arduino using `sudo apt-get install arduino` since it wouldn't be the same Arduino IDE. Instead install it from the website.

When opening for the first time the Arduino IDE, you should see this : 

![Arduino IDE](https://www.digikey.com/-/media/MakerIO/Images/blogs/2018/Introduction%20to%20the%20Arduino%20IDE/Cover.jpg?la=en&ts=accbf25e-470b-4acf-9c0a-2922e5f798e6)

You can close Arduino IDE if you have it opened.  
We will now put the libraries to the right folder. Copy all the content of the libraries folder (from the repository) to the following paths (depending on the OS you are in) : 

* [WINDOWS] ~/Documents/Arduino/libraries/
* [OSX] ~/Documents/Arduino/libraries/
* [LINUX] ~/sketchbook/libraries/

If the folders stated above are not present, you can create them. Once you launch the Arduino IDE, it will search for libraries in these folders.

Once the libraries are copied, try opening the file using the IDE [AutonomousSailboat.ino](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/blob/master/AutonomousSailboat/AutonomousSailboat.ino). The file should be present in the folder that you have copied at the beginning.

You should now see this : 

![Arduino IDE Autonomous Sailboat](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/arduinoIDE.PNG)

If you dont have the same tabs as in the pictures, simply drag and drop the files contained in the __**AutonomouSailboat**__ folder into the IDE. Both *.cpp and *.h files.

Now change your board and port to match the one you have.

![Arduino IDE Autonomous Sailboat](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/screenshotArduinoIDE.png)

To do this, go to the Tools bar and change the board as shown in the picture. You can also change the Port to match on which USB the Arduino is connected.

Once this is done, the code can be uploaded to the Arduino. Click on the arrow on the top left of the IDE (called "Upload"), and the code should be uploaded to the Arduino.

Now that you know how to upload the code, we will modify it to match your hardware on the [Next page](https://github.com/Plymouth-Sailboat/SailBoat-Meca/wiki/Hardware-Configuration).
