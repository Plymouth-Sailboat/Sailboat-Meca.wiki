# Sensors Connectors
Multiple connectors are available on the Arduino Interface Board. Every connectors use the JST connectors. The PH series to be more specific. These connectors are very common in sensors and modules used in robotics. They are robust connectors and ensure good connections between the different components.

You might have to change the order of your cables on the connector or completely change the connector itself if the sensor is not compatible. This section will list the different connectors and the pinout on the PCB. The following section will explain how to change the connectors or the order of the cables.

## Connector list
There are 4 types of connectors on the PCB for sensors/modules : I2C, Serial, Analog and Digital.  
There is 1 type of connector on the PCB for actuators : servo motor standard 3-pin connector.

The communication protocols and how they work will not be explained in this page. Please refer to online guides if you want to know how they are used.

### I2C
The I2C connector is a 4-pin JST-PH-S4B connector. The pins are GND,5V,SCL (Clock) and SDA (Data). From the top view, the sensor/module connector cable should go in this order : 

<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/jst-ph-s4b-I2C.jpg" width=400/>

### Serial
The Serial connector is a 4-pin JST-PH-S4B connector. The pins are GND,5V,Tx,Rx. It follows the same order as the I2C for power : 

<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/jst-ph-s4b-Serial.jpg" width=400/>

### Analog
The Analog connector is a 3-pin JST-PH-S3B connector. The pins are GND,5V and Analog. This is used for the wind sensor for example : 

<img src="https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/jst-ph-s3b-A.jpg" width=400/>

### Digital
The Digital connector is a 2-pin JST-PH-S2B connector. The pins are GND,Digital. The power at 5V is not given on this connector. If it is needed, it should be connected to another connector. This is used for the wind anemometer for example, or to count encoders : 

![JST-PH-S2B-D](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/jst-ph-s2b-D.jpg)

## Preparing the cables
### If the connector is right but the order is wrong
You simply need to remove the cable from the connectors and reorder them. This is simply done by pulling, with the help of a screwdriver, the component locking the cable. Don't pull too much as this might break the connector.

Here is a video which explains better the mechanism. It is suggested to watch at 3:46 to see how to disassemble the connector : [Video](https://youtu.be/kRvDgiX4Sk4?t=226)

### If the connector is wrong
If the connector is wrong, you will need to change the connector. **It is recommended** to buy a fully wired connector instead of wiring yourself the connector with the clamps. If you have the right tools and you know what you are doing, then you probably won't read this part.

You can either buy a fully wired with the wires already in the connector, or wires with clamps and the connector separately.  
Then you will have to solder the wires from the sensor/module to the wires of the connector.

 ![Caution](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/goodbad.jpg)