You will need a solder station to be able to solder the cards. Please be careful with these tools, they are **hot** !

Soldering on PCB boards doesn't require that much skill to do, but to do a proper solder you need some. This is a crucial step for robustness of the PCB boards. A bad solder might not connect the pins properly, have mechanical play which would break the solder, etc...

If you are a novice in this field, we suggest you read [this quick start guide](https://www.build-electronic-circuits.com/how-to-solder/) or for better and proper information [go here](https://learn.sparkfun.com/tutorials/how-to-solder-through-hole-soldering).

<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/BackArduinoInt.jpg" height="500" />
<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/FrontArduinoInt.jpg" height="500" />

The pictures show the Arduino Interface board, front and back. This board is to be connected to the Arduino and acts as a connector interface to the sensors, as well as power distribution to the different components of the boat.

Follow carefully the BOM to solder the right components to the board : [BOM for the Arduino Interface Board](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board1-Arduino/BOM.xlsx). The references should be written on each side of the components. Follow the BOM to know in which place the components have to be soldered.
Another way is, if you are comfortable with the CAD software KiCad, is to look directly at the [https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board1-Arduino/Arduino%20Interface.kicad_pcb](KiCad PCB file).

The same goes for the Raspberry Pi board :  [BOM for the RPI Interface Board](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/Electronic%20Board/Sailboat%20Kicad/Board2-RPI/BOM.xlsx). The Raspberry Pi board is a lot easier since it only involves Pin headers.