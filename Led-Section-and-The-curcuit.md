**Approach**
My first approach to this project was, getting the leds to light up to different volumes when the sound sensor is working. I chose this approach to start out with because this is my first project working with an Arduino and i wanted some practice with building the circuit and making a C code in the software. 

The way you connect the leds and Arduino is i used a 330 ohm resistor that went from ground on my breadboard to the negative or ground side of the led. Then i used a jump wire from the positive side of the breadboard to the digital pin input for the Arduino. This step was completed for the other 7 leds that i used depending on what your project is you will not need that many leds.

This is a video demonstration of how you can connect your led to the Arduino.  
https://www.youtube.com/watch?v=e1FVSpkw6q4

The connection for the sound sensor goes as follows: 
There are four pins available to you on on the sensor, you will connect you GND pin to the GND on the Arduino using a jump wire. After that you will connect your 5v or + on pin to the 5v on the Arduino. Now to get both Analog and digital reading you will connect D0 to D0 and A0 to any of the digital pins, in my case it was pin2.

**Below is the circuit diagram for the sound sensor and the circuit board.**
https://github.com/banahero/ECE387-Midterm/blob/master/600px-Sidekick_35_1.png?raw=true 
**Code**
// Arduino pin numbers
const int DO_pin = 2;

const int AO_pin = 0;
Above is where i declared the two pins where i what the two analog and digital pins i want to use 

int frequency; // All by leds are declared here 
int led1 = 3;

int led2 = 4;

int led3 = 5;

int led4 = 6;

int led5 = 7;

int led6 = 8;

int led7 = 9;




 
void setup() { // These are my output leds so led1 goes to an output. 
  pinMode(DO_pin, INPUT);

  pinMode(led1, OUTPUT);

  pinMode(led2, OUTPUT);

  pinMode(led3, OUTPUT);

  pinMode(led4, OUTPUT);

  pinMode(led5, OUTPUT);

  pinMode(led6, OUTPUT);

pinMode(led7, OUTPUT);
  
Serial.begin(9600); // Sets the data rate in bits per second
}

This loop is where i decide when my volume is low or high. so if the picture below reads a certain value then it will set the led corresponding to it high then if its below it is will send it low again. 
This video shows how the led worked with the sensor through the loop and the if else statements.
void loop() {

    if (frequency > 31) {
    digitalWrite(led1, HIGH);
  }
   

  if (frequency < 31) {
    digitalWrite(led1, LOW);
  
  }
    

  if (frequency > 35) {
    digitalWrite(led2, HIGH);
  }
    

  if (frequency < 35) {
    digitalWrite(led2, LOW);
  }
    

   if (frequency > 40) {
    digitalWrite(led3, HIGH);
  }
    

    if (frequency < 40) {
    digitalWrite(led3, LOW);
  }
    

    if (frequency > 45) {
    digitalWrite(led4, HIGH);
  }
    

    if (frequency < 45) {
    digitalWrite(led4, LOW);
  }
    

    if (frequency > 50) {
    digitalWrite(led5, HIGH);
 
   }
    

    if (frequency < 50) {
    digitalWrite(led5, LOW);
  
   }
    
    

   if (frequency < 55) {
    digitalWrite(led6, HIGH);
  
   }
    
    if (frequency < 55) {
    digitalWrite(led6, LOW);
  
   }
    
    if (frequency < 60) {
    digitalWrite(led7, HIGH);
  
   }
    
    if (frequency < 60) {
    digitalWrite(led7, LOW);
   
  }

frequency = analogRead(AO_pin);
  
Serial.print(digitalRead(DO_pin));
  
Serial.print("-");
  
Serial.println(analogRead(AO_pin));
} 


This part is just printing so i can see the volume coming in.
https://github.com/banahero/ECE387-Midterm/blob/master/Screen%20Shot%202017-03-16%20at%207.01.47%20PM.png
This image shows the serial monitor with out a delay so it bring the current volume that it is hearing.

This image shows the code with delay in it. Delays make the code print the results slower so your led will stay on for quite a given amount of time
https://github.com/banahero/ECE387-Midterm/blob/master/Screen%20Shot%202017-03-16%20at%207.03.36%20PM.png?raw=true

This video shows that when i blow into the microphone the different leds mic the volume the led is lit up
https://github.com/banahero/ECE387-Midterm/blob/master/IMG_1759.MOV




