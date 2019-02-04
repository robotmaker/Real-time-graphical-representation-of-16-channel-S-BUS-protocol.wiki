The Sketches here are Arduino and Processing Sketches which enables you to:
1. Use an Arduino (e.g. Nano, Mini, Micro) to read and interpret the 16 Channel S-Bus on your Frsky receivers (such as the XR8 or XR4) and to expand the number of servos or other devices on your radio controller model to make full use of the 16 channels.
1. use the processing.org sketch to visualize and simulate the 16 channel S-Bus used on Frsky receivers. By using processing sketch you can visualize (in real-time)  the position of the sticks, switches and sliders on the Trananis transmitter. I've only tested it on the Frsky SBUS, but should work with any radio equipment that uses the standard SBUS protocol (such as Futuba).  

I'm using a Frsky Trananis transmitter and the XR8 & XR4 receiver's for this project as these have the S-Bus communication port for control of up-to 16 channels on a single bus.

**Why is this useful, I hear you ask?**
 
Well, quite a few reasons actually. The XR8 or XR4 only have 4 connectors for servos, so it's useful to use an Arduino (e.g. a Mini, Micro or Nano) to expand the number of servos on your RC model (using the PWM pins) or use digital and analogue pins as digital input and output switches e.g. to turn on lights, sound a buzzer, turn on a camera or control a gimbal,  trigger telemetry or perhaps launch a parachute! 

You'll need to dedicate one pin of the Arduino serial RX pins to read the SBUS data (inverted 10.000 baud, even, 2-stop) and  PWM pins for controlling the servos and other digital output pins; as you like. Not all Arduino's can read that fast but works well with the Arduino Nano and Arduino Mini. 

To visualize the 16 channel SBUS, use the processing.org sketch and connect a USB port a FTDI converter Arduino (configured to read inverted serial data)  [See the Video](https://www.youtube.com/watch?time_continue=71&v=UAR65jER6WY).  

The processing.org sketch, merely graphically displays the S.BUS data so you can simulate the results of the S.BUS in advance. The processing.org  sketch is Java and  almost identical to the Arduino C++ script; so this was quite easy to convert to a sketch.
 
[Read All about it here:](http://www.robotmaker.eu/ROBOTmaker/quadcopter-3d-proximity-sensing/sbus-graphical-representation)

Please Note: that this is merely our own interpretation of the S.BUS which is probably not be 100% correct.  Our solution hasn't been stress tested or performance tested, so we don't recommend to use this method for your main control of a quadcopter without through testing. It's probably however  OK to be used for non-critical actuations e.g. turning on lights, buzzers, cameras  etc, and is not critical if something should go wrong.

Inverted signal: Which means the Arduino can't read this straight out-the-box without being inverted. We just used a simple transistor + resistor circuit to invert the signal. Others have used invertors. Unfortunately it's not possible to read inverted signals on the Arduino UART, but on some other microcontroller this is possible (e.g. certain Microchip PIC controllers can be configured to read inverted signals)

* **Baud Rate:** 100000 (Yes - that is a non-standard  baud rate and rather fast for some micro-controller UARTs' to keep up with.)
* **Partity:** Even

* **StopBits:** 2

* **Packet size:** 25 Bytes in one packet- which contains all 16 channels and fail-safe information

* **Channel Bits:** The Channels are 11 bits in length, so the bytes need to be split-up (explained below) 

* **Start Byte:**is B1111000 (240) which arrives as MSB (i.e. highest bit arrives first). I decided not to convert this to MSB and so I'm searching for B00001111 (15) as the start byte instead.

* **Stop Byte:** B0000000. The bytes arrive in MSB, but are assembled as little Endian, which means some bytes from the subdequent byte need to  comes before the 1st byte (confused? - you are not alone, but this is explained more below)

**Logic of S.BUS packet to channel conversions**
The program starts by checking the serial port for data. If data arrives, it then does some validation of that data such as:
* Is this a start byte?
* Is the byte counter at 1? or are we in the middle of a packet?
* Is the 25th byte a '0'? - then we have a good packet, other wise the packet has been lost some bytes

****Conversion of S.BUS to create Channel 1:**
Buffer[0] contains the start byte value of 15,  so this is ignored. The first byte appears in Buffer[1]
The Channels are 11 bits in length, so we use the 1st bytes (8 bits) + the 1st 3 bits of the second byte. As this little Endian we actual need the last 3 bits of the second byte which is in fact the first bytes. Pictures normally help here.
The 1st channel = 1st byte + 3 bits from the 2nd byte
* This channel packet of 11 bits is  then read backwards. 
* As the inByte variable is already converted to integers we can move bits along as follows:
*  byte 1 = 00000000 00000011  (say the value is 3)
*  byte 2 = ‭01100100‬  (say the value of the 2nd byte is 100) 
but we are only interested in the last 3 bits which need to be moved in front of the 1st byte,...
 * byte 2 = ‭01100100 00000000 - ...So shift this byte along left by 8 and it looks like this 
* byte 2 = | (or) the two bytes together and you get this
* byte 1 =    00000000 00000011
* byte 2 =    ‭01100100 00000000
* Channel 1 = 01100100 00000011 <- the intermediate result
 But we were only  interested in the 1st 3 bits of byte 2 so we need strip the 1st 5 bits by and-ing with 2047 (11 bits) & (and) the two together and you get this....
* Channel1 = 01100100 00000011 
*  2047     = 00000111 11111111
* Channel1 = 00000100 00000011 <- the final result
The bytes are litte Endian which means that to read the full
* Channels[1]  = ((buffer[1]|buffer[2]<<8) & 0x07FF); //The first Channel

**Conversion of S.BUS to create Channel 2:**   
 * 2nd Channel = last 5 bit of byte2 and 8 bits of byte 3. Here we need to play around some more.
*  Remove the 1st 3 bits of byte2 by pushing them off to the right
*  byte 2   = 00000000 ‭01100100
*  byte 2   = 00000000 ‭00001100 moved 3 to the right
*  byte 3   = 00000000 ‭01010100 lets say that byte 3 is this
* byte 3   = 00001010 10000000 moved 5 to the left to get the 5 bytes we need in place (remember this is MSB so bits in byte 3 comes before bits in byte 2)
*  | (or) byte 2 and 3 them together to get the 11 bits in place for channels2
*  byte 2   = 00000000 ‭00001100 
*  byte 3   = 00001010 10000000 
* Channel2 = 00001010 10001100 < - result of| (or-ing) them together 
* again we were only  interested in 11 bits so strip the package by and-ing with 2047 (11 bits)
* & (and) the two together and you get this....
* Channel2 = 00001010 10001100 < - interim result of| (or-ing) them together 
* 2047     = 00000111 11111111 
*  Channel2 = 00000010 10001100 < - result of &  (and-ing) them together 
* Channels[2]  = ((buffer[2]>>3|buffer[3]<<5)  & 0x07FF);

**Conversion of S.BUS to create Channel 3:**
* 3rd Channel = last 2 bit of byte3 and 8 bits of byte 4 and some bits from byte 5. 
* Here we have even more to play around with. Someone with a sense of humour surely designed this. 
* Talk about "why make things simple if we can make it very difficult..."
* Remove the 1st 6 bits of byte3 by pushing them off to the right
* byte 2   = 00000000 ‭00001100 
*  byte 3   = 00000000 ‭00000001 moved 6 to the right
* byte 4   = 00000000 10101010 lets say that byte 4 is this
*  byte 4   = 00000010 10101000 moved 2 to the left to get the  bytes we need in place
* | (or) byte 3 and 4 together to get the 11 bits in place for channels3
*  byte 3   = 00000000 ‭00000001
*  byte 4   = 00000010 10101000
* Channel3 = 00000010 10101001 < - result of| (or-ing) them together 
*  byte 5   = 00000000 10110101 lets say that byte 5 is this
* byte 5   = 11010100 00000000 moved 10 to the left to get the  bytes we need in place
* Channel3 = 00000010 10101001 < - result of prrevious| (or-ing) them together 
* Channel3 = 11010110 10101001 <- result of or-ing shift byte 5 and previous or-ing
*  | (or) byte 5  together with the current channel 3  to get the 11 bits in place for channels3
*   again we were only  interested in 11 bits so strip the package by and-ing with 2047 (11 bits)
* & (and) the two together and you get this....
* Channel3 = 11010110 10101001 <- result of or-ing shift byte 5 and previous or-ing
* 2047     = 00000111 11111111 
* Channel3 = 00000110 10101001 < - result of &  (and-ing) them together 
* ...and so on

BTW: I originally developed this to parse my 360 degree proximity sensor data to a drone flightcontroller for autonomous flight (the project is still on-going).  

You can follow me here:

- http://www.robotmaker.eu/ROBOTmaker/quadcopter-3d-proximity-sensing/sbus-graphical-representation
- https://www.facebook.com/ROBOTmaker-1710927162471276/

Have fun with this and share your work :-)

Colin