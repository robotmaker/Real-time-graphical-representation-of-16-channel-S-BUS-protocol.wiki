This Arduino and Processing Sketch enables you to read and visualize the 16 channel S-Bus used on Frsky receivers; such as the XR8. By using processing sketch you can see real-time graphical display of the sticks, switches and sliders on the Trananis transmitter. 

Why is this useful? Well, quite a few actually. The XR8 or XR4 have only a 4 servo connectors so it's useful to use an arduino (e.g. nano) to expand this to as many as you want or to use one of the channels as a digital switch e.g. to turn on lights, sound a buzzer, trigger telemetry or perhaps launch a parachute! 

I originally developed this to parse my 360 degree proximity sensor data to a drone flightcontroller for autonomous flight.    

I'm using a Frsky Trananis & XR8 receiver which support the S-Bus communication port for control of up-to 16 channels (e.g. Servos) on a single bus.
 
The processing.org sketch, merely graphically displays the S.BUS data so you can simulate the results of the S.BUS in advance. The processing.org  sketch is Java and  almost identical to the Arduino C++ script; so this was quite easy to convert to a sketch. 

Have fun with this and share your work :-)


You can follow us here:

- http://www.robotmaker.eu/ROBOTmaker/quadcopter-3d-proximity-sensing/sbus-graphical-representation
- https://www.facebook.com/ROBOTmaker-1710927162471276/
