We will change two files to configure the sailboat hardware. This concerns matching the pins number to the sensors, matching the address of the different I2C modules and enter the different parameters for the controls (rudder and sail : min and max angles).

Normally, you would have attached the Sail actuator to the "Sail" connector, the Rudder actuator to the "Rudder" connector, etc...  
If not, the configuration can be changed to match your hardware configuration.

# Matching the Connector Pin Number and I2C Adresses
The file that contains the different pin numbers is the [AutonomousSailboat/libraries/Sailboat/config-Sailboat.h](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/blob/master/AutonomousSailboat/libraries/Sailboat/config-Sailboat.h) file.

# Boat and Sensor parameters
Each sensors might have different minimum and maximums. For instance, our wind sensor gives us a reading of 0.23V when the wind sensor is at 0 degrees, and 4.83V when at 359 degrees. We have to put those parameters to have the right readings of the sensor.

The parameters can be found by testing the sensor with the Arduino in an independent sketch (project) to see what it reads.

You will have to create a new file for your own boat. But let us see an example file such as ours [AutonomousSailboat/libraries/Sailboat/config-SailboatSmall.h](https://github.com/Plymouth-Sailboat/SailBoatArduinoInterface/blob/master/AutonomousSailboat/libraries/Sailboat/config-SailboatSmall.h).