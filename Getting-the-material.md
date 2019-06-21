First you will need to list and purchase all the material to transform your sailing robot into an autonomous robot.  
If you have everything, go directly to [building the custom board](Building-the-board).

For that you need 3 main components : 
* Computation
* Sensors
* Actuators

The **Computation** part is composed of the custom board the next steps will help you assemble, of a Raspberry Pi and an Arduino Mega 2560. The list of all the components and their prices are available on the [Bill of Material](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/BOM.xlsx) (BOM).

The **Sensors** are of your choices. But a bare minimum to render your sailing robot autonomous must be : the GPS, the IMU and the Wind Sensor. If you don't know which ones to buy we suggest : 
* GPS : [Ultimate GPS](https://www.adafruit.com/product/746)
* IMU/AHRS : [XSens](https://www.xsens.com/products/mti-1-series/)
  * Since this AHRS is quite expensive you can find cheaper ones from [Sparkfun](https://www.sparkfun.com/pages/accel_gyro_guide) for example. (Note that AHRS fusions the data with the compass to get the heading compared to the North while some IMUs will reset the orientation when started. Be careful to take an IMU with a magnetometer.)
* Wind Sensor : [InSpeed](https://www.inspeed.com/wind_speed_direction/Vane.asp)
  * Another expensive sensor. You can easily make one yourself with tutorials online.

The **Actuators** depends on your hardware. Unfortunately it won't be possible to help you on how to choose your motor since it highly depends on your robot. Nevertheless, we suggest **servomotors**, one that is strong for your sail and a weaker one for your rudder. We suggest [KingMax](http://www.kingmaxhobby.com) servomotors for small sailboats (< 1.5m Length Over All) and [RMG Sailwinch](https://www.rmgsailwinch.com.au) for bigger boats. You can find servomotors in these brands which have already a winch to roll the cables.

**Don't hesitate to look at the [BOM](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/BOM.xlsx) to see all the parts we used.** The BOM is composed of multiple sheets, categorizing the different parts (Sensors, Computation, Board Components and Mechanical Parts).

The main components are listed below : 
* Raspberry Pi
* Arduino Mega 2560
* Actuator for Sail
* Actuator for Rudder
* Components for the custom board. Refer to the [BOM](https://github.com/Plymouth-Sailboat/Sailboat-Meca/blob/master/BOM.xlsx)
* The sensors you need. The bare minimum being the GPS, the IMU and the Wind Sensor.

Next we will explain how to assemble everything to make the control box. Two ways are presented, one with off-the-shelf components and one with a full compact custom board.

The off-the-shelf control box will be cheaper but might not be as compact as the custom control box.

**If you don't want to build the custom board**, please follow [this page](Off-the-shelf-control-box).  
**If you want to build the custom board**, skip to the page [building the custom board](Building-the-board).