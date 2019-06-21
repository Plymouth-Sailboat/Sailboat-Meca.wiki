# Material

To assemble the off-the-shelf box, you need these components : 
* Arduino Mega
* Raspberry Pi 3
* [Mega Groove Shield](http://wiki.seeedstudio.com/Grove-Mega_Shield/)
* [Adafruit Servo Shield](https://www.adafruit.com/product/1411)
* 5V External Battery (Power bank) with 2A capability
* 5V External Battery (Power bank) for the servo motors

**Note that in this configuration, the Arduino is powered by the Raspberry Pi. This means that the sensors will also be powered by the Raspberry Pi. Please be careful that all sensors sums up using less power than the Raspberry Pi can allow.**

The Groove Shield and the Servo Shield can be bought through different distributor such as DigiKey or Mouser. This shield is used to connect all the different sensor of the sailboat.

The Servo Shield used here is made for the Arduino Uno while we use an Arduino Mega. Yet the board is compatible on the Mega by adding jumper wires between different pins as it will be explained later. This board is used to control the Servomotors controlling the rudder and the sail.

# Mega Groove Shield on the Arduino Mega
![Arduino Groove Shield](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/groovearduino.jpg)

First we will stack the Groove shield on the Arduino Mega. Simply stack the board on top of the Arduino Mega by matching the pins to the header of the Arduino. If it doesn't go all the way into the pin header, don't worry, it is supposed to be like this.

At this point you should connect all your sensors to this board, which will be explained on the [Next Page](https://github.com/Plymouth-Sailboat/SailBoat-Meca/wiki/Preparing-the-sensor-cables-for-the-box). We will simply show how to assemble the box without the connectors here.

# Adafruit Servo Shield on the Mega Groove Shield
![Arduino Servo](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/arduinoservo.jpg)

This shield cannot work as such with an Arduino Mega. To make it work, take two jumper cables, and attach the pins 20 and 21 from the Mega Groove Shield to the pins SDA and SCL of the Servo Shield respectively.

Once all your connectors are connected, stack up the Arduino Servo Shield on top of the Mega groove shield. You might have to squeeze a little because of the jumper cables on the SDA and SCL pins. Don't squeeze too much as to damage the cables.

This shield also needs an external power for the servomotors. Attach your 5V battery to the corresponding pin left of the above picture (pins 5V and GND).

# Arduino Mega and Raspberry Pi 3
Simply connect the Raspberry Pi 3 to the Arduino Mega through USB. The power and the data will pass through the USB cable.

Power the Raspberry Pi 3 using another battery with the 2A capability by using a micro USB. By powering the Raspberry Pi 3 the whole system will turn on (Arduino and Raspberry Pi 3) altogether.

# Assembled Control Box
The Assembled Control Box looks like this :  
![Assembled System](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/off-the-shelf.JPG)


# Changing the configuration file
Since the Servo motors are not directly connected to the Arduino, the configuration file should be modified accordingly. This is explained in the [Preparing the Arduino](https://github.com/Plymouth-Sailboat/SailBoat-Meca/wiki/Preparing-the-Arduino) part of the installation.

But first look at the [Next Page](https://github.com/Plymouth-Sailboat/SailBoat-Meca/wiki/Preparing-the-sensor-cables-for-the-box) to have the corresponding connectors for your sensors. If your sensors have the right connectors, you can go directly to [Preparing the Arduino](https://github.com/Plymouth-Sailboat/SailBoat-Meca/wiki/Preparing-the-Arduino).
