Here is listed the frame of each components of the boat.  
All references are right-hand orientated (meaning that if you turn left, the angle is positive) :  
![frameref](https://raw.githubusercontent.com/Plymouth-Sailboat/plymouth-sailboat.github.io/master/img/Wiki/frameref.png)

The wind sensor gives a value that is in the frame of the boat.  
The IMU gives a heading in the North-East frame. Not to be confused with the right-hand orientation, the heading is north compared to the boat. Meaning that in the figure above, the heading is around (20*pi/12)=5.23 or (-4*pi/12)=-1.04.  
True wind is calculated using the wind sensor, to give a wind in the North-East frame.