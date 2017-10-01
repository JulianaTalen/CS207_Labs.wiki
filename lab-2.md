/*
  Blink

  Turns an LED on to make SOS in morse code using the different brightness of the light.

  On my Ardunio the LED is attached to digital pin 9. 

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman
  modified 28 Sep 2017
  by Juliana Talen 

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/Blink
*/
int led = 9;          // the spot on the Ardunio where I plugged my LED in
int high = 255;       // high brightness level that the LED will become when high is used in the code
int low = 80;         // low brightness level that the LED will become when low is used in the code
int uTime = 240;      // the pace that the code will be read


// the setup function runs once when you press reset or power the board
void setup() {
  pinMode(led, OUTPUT);  // initialize digital pin "led" as an output.
}

// the loop function runs over and over again forever
void loop() {               // first set of code is morse code for "S"
  analogWrite(led, high);   // turn the LED on full brightness 
  delay(uTime);             // wait for a second
  analogWrite(led, low);    // turn the LED to a lower brightness level 
  delay(uTime);            
  analogWrite(led, high); 
  delay(uTime);
  analogWrite(led, low);     
  delay(uTime); 
  analogWrite(led, high); 
  delay(uTime);
  analogWrite(led, low);    
  delay(3*uTime);           // wait for 3 seconds on low brightness before moving onto next section of code
                            // second set of code is morse code for "O"
  analogWrite(led, high); 
  delay(3*uTime);           // wait 3 seconds on high brightness 
  analogWrite(led, low);     
  delay(uTime); 
  analogWrite(led, high); 
  delay(3*uTime);
  analogWrite(led, low);     
  delay(uTime); 
  analogWrite(led, high); 
  delay(3*uTime);
  analogWrite(led, low);    
  delay(3*uTime);            // wait 3 seconds on low brightness 
                             // last set of code is morse code for "S"
  analogWrite(led, high);    
  delay(uTime);                       
  analogWrite(led, low);    
  delay(uTime);              
  analogWrite(led, high); 
  delay(uTime);
  analogWrite(led, low);    
  delay(uTime); 
  analogWrite(led, high); 
  delay(uTime);
  analogWrite(led, low);     
  delay(7*uTime);           // wait 7 seconds on low brightness then repeat code from inside the loop 

}
