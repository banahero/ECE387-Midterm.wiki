**Approach**
My first approach to this project was, getting the leds to light up to different volumes when the sound sensor is working. I chose this approach to start out with because this is my first project working with an Arduino and i wanted some practice with building the circuit and making a C code in the software. 

The way you connect the leds and Arduino is i used a 330 ohm resistor that went from ground on my breadboard to the negative or ground side of the led. Then i used a jump wire from the positive side of the breadboard to the digital pin input for the Arduino. This step was completed for the other 7 leds that i used depending on what your project is you will not need that many leds.

This is a video demonstration of how you can connect your led to the Arduino.  
https://www.youtube.com/watch?v=e1FVSpkw6q4

The connection for the sound sensor goes as follows: 
There are four pins available to you on on the sensor, you will connect you GND pin to the GND on the Arduino using a jump wire. After that you will connect your 5v or + on pin to the 5v on the Arduino. Now to get both Analog and digital reading you will connect D0 to D0 and A0 to any of the digital pins, in my case it was pin2.

**Below is the circuit diagram for the sound sensor and the circuit board.**
https://github.com/banahero/ECE387-Midterm/blob/master/600px-Sidekick_35_1.png
 
**Code**





