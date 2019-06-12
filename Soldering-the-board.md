You will need a solder station to be able to solder the cards. Please be careful with these tools, they are **hot** !

Soldering on PCB boards doesn't require that much skill to do, but to do a proper solder you need some. This is a crucial step for robustness of the PCB boards. A bad solder might not connect the pins properly, have mechanical play which would break the solder, etc...

If you are a novice in this field, we suggest you read [this quick start guide](https://www.build-electronic-circuits.com/how-to-solder/) or for better and proper information [go here](https://learn.sparkfun.com/tutorials/how-to-solder-through-hole-soldering).

## Soldering the Arduino Interface Board
<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/BackArduinoInt.jpg" height="500" />
<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/FrontArduinoInt.jpg" height="500" />

The pictures show the Arduino Interface board, front and back. This board is to be connected to the Arduino and acts as a connector interface to the sensors, as well as power distribution to the different components of the boat.

Follow carefully the BOM to solder the right components to the board : [BOM for the Arduino Interface Board](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board1-Arduino/BOM.xlsx). The references should be written on each side of the components. Follow the BOM to know in which place the components have to be soldered.
Another way is, if you are comfortable with the CAD software KiCad, is to look directly at the [KiCad PCB file](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board1-Arduino/Arduino%20Interface.kicad_pcb).

You don't have to solder every connectors for sensors and actuators. But only those you need (among the I2C, Serial or Servo motors connectors).

**Be careful of the direction of the components, mostly the connectors. The boards uses both faces. One face will connect to the Arduino and the other to the RPi Interface Board. The component must be placed where its reference is printed on the PCB. Then soldered on the opposite face.**

### Battery Connector and Switch
Two connectors might be different depending on your materials. One is the battery connector and the other is the switch.

The battery connector is simply cables soldered to the big holes in the middle, Reference J5. In our case, HXT 4mm connector was soldered to the box such as these ones : 

<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/s-l640.jpg" height="200" />

The two other pair of holes over the battery input are battery outputs, in case that another motor or module needs power from the battery.

The Switch connector is Reference J8 and J10, on the bottom right of the board. The switch can be bypassed by putting jumpers on the connector over it J9. Please be careful when bypassing the switch and follow carefully the signs on the side of the jumper connector. Connect + with + and - to -.

The switch connector is to attach an external switch for the boat. A simple switch is demonstrated as follows : 

![Switch Image](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/Switch.png)

Our boat uses this switch from RMG that can be attached directly : [RMG Switch](https://www.rmgsailwinch.com.au/rmg/categories/RMGSwitch/).


## Soldering the RPi Interface Board
Soldering the components is the same for the Raspberry Pi board :  [BOM for the RPI Interface Board](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board2-RPI/BOM.xlsx). The Raspberry Pi board is a lot easier since it only involves Pin headers.