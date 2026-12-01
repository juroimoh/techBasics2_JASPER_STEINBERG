**Disclaimer:** This `.md` contains my personal learning diary for Tech Basics II. I will try making the formatting easy to follow.

# Learning Log

## 13/10/26 Notes (week 1)

Today was the first day and introduction to the Arduino device and program.  
We only made a light flash using the following code:  
```
void setup() {
  // put your setup code here, to run once:
  pinMode(13, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(13, LOW);
  delay(300);
  digitalWrite(13, HIGH);
  delay(300);
}
```
My Arduino box was missing a USB cable (15) so as of writing this I have swapped to a different box (35).  

Current ideas for the final project include joystick controls for my game Dangan, a simple screen LED-based movement game, or collaborating with Hendrik to make physical controls for his Tech Basics I game, which has more controls than Dangan.  

## 20/10/26 Notes (week 2)

Today we further explored lights using the breadboard and power supply.  

This code flashes three lights and then keeps them on:  
```
const int redLED = 2;
const int yellowLED = 3;
const int greenLED = 4;

void setup() {
  pinMode(redLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(greenLED, OUTPUT);
}

void loop() {
  digitalWrite(redLED, HIGH);
  digitalWrite(yellowLED, HIGH);
  digitalWrite(greenLED, HIGH);
  delay(500);
  digitalWrite(redLED, HIGH);
  digitalWrite(yellowLED, LOW);
  digitalWrite(greenLED, LOW);
  delay(50);
  digitalWrite(redLED, LOW);
  digitalWrite(yellowLED, HIGH);
  digitalWrite(greenLED, LOW);
  delay(50);
  digitalWrite(redLED, LOW);
  digitalWrite(yellowLED, LOW);
  digitalWrite(greenLED, HIGH);
  delay(50);
}
```
Resistor Color Codes:  
<img width="500" src="https://github.com/user-attachments/assets/c3d24317-307f-41e0-b0bd-95a99e57e4c3" />  

`digitalWrite` is used for LED lights.  
`analogWrite` is used for RGB lights.  

Using the RGB light, this code flashes new colors:  
```
const int redLED = 9;
const int greenLED = 10;
const int blueLED = 11;

void setup() {
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);
  pinMode(blueLED, OUTPUT);
}

void loop() {
  setRGB(255,255,0); // yellow
  delay(300);
  setRGB(0,255,255); // cyan
  delay(300);
  setRGB(255,0,255); // purple
  delay(300);
}

void setRGB(int r, int g, int b){
  analogWrite(redLED, r);
  analogWrite(greenLED, g);
  analogWrite(blueLED, b);
}
```

## 27/10/26 Notes (week 3)

`analogWrite()` uses PWN pins, allowing for analog signals.  
- 0 - 255 (0v to 5v)  

Analog signals are **continuous** and vary **smoothly** over time (PWN pin like ~3, not pin 13).  
Digital signals are **discrete** and are usually represented with binary (0 or 1).  

Demo of the oscilations:  
```
void setup() {
  pinMode(3, OUTPUT);
}

void loop() {
  analogWrite(3, 255); // always on (5v)
  analogWrite(3, 127); // half on, half off
  analogWrite(3, 50); // sometimes on, mostly off
  analogWrite(3, 0); // always off (0v)
}
```

Blinking LED:  
```
const int LED_PIN = 3; // ~ PWM pin (between power values 0-255)
void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  analogWrite(LED_PIN, 200);
  delay(300);
  analogWrite(LED_PIN, 5);
  delay(300);
}
```

Fade in/out an LED:  
```
const int LED_PIN = 3;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  for (int i = 0; i <= 255; i += 5) { // (START; END; STEP)
    analogWrite(LED_PIN, i);
    delay(15);
  }

  for (int i = 255; i >= 0; i -= 5) {
    analogWrite(LED_PIN, i);
    delay(15);
  }
}
```

Fading an LED using a potentiometer:  
```
const int POT = A0;
const int LED_PIN = 3;
int reading = 0;
int brightness = 0;

void setup() {
  pinMode(POT, INPUT);
  Serial.begin(9600);
}

void loop() {
  reading = analogRead(POT);
  Serial.print("Potentiometer: ");
  brightness = map(reading, 0, 1023, 0, 255);
  Serial.println(reading);
  analogWrite(LED_PIN, brightness);
}
```
<img width="300" src="https://github.com/user-attachments/assets/1346b10a-33dc-4174-b896-acbf7126ef4a" />  

Detecting light using a photoresistor using the same code as above (we detect using the same pins):  
<img width="300" src="https://github.com/user-attachments/assets/a943fa89-b5cd-414e-a7e7-057a0ba600c3" />  

## 03/11/26 Notes (week 4)

Introduction to sound!

**Active Buzzer:** Produces sound directly when connectefd to power (built in oscillator, defined pitch).  
**Passive Buzzer:** Requires a signal in order to make a sound.  

Basic sound on a passive buzzer:
```
const int buzzerPin = 8;

void setup() {
  pinMode(buzzerPin, OUTPUT);
  tone(buzzerPin, 200, 1000); // tone(pin, frequency, duration)
}

void loop() {
}
```

Input pitch on a passive buzzer:
```
const int buzzerPin = 8;
int input = 0;

void setup() {
  Serial.begin(9600);
  pinMode(buzzerPin, OUTPUT);
  delay(1000);
  Serial.println("Enter the pitch you want to play:");
}

void loop() {
  if (Serial.available() > 0) {
    input = Serial.parseInt();
    Serial.println(input);
    tone(buzzerPin, input, 500);
  }
}
```

Repo for ultrasonic sensor: https://github.com/cqx931/techBasics2_2026/blob/main/week4/3_ultrasonic/3_ultrasonic.ino  

Detecting a close object = play sound:
```
const int trigPin = 9;
const int echoPin = 10;
const int soundPin = 2;

long duration;
int distance;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(soundPin, OUTPUT);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);

  Serial.print("Duration ");
  Serial.print(duration);
  Serial.print(" microseconds | ");

  distance = duration * 0.034 / 2; // Speed of sound wave divided by 2 (go and back)

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  if (distance < 30) { // THIS PART PLAYS A SOUND IF THE DISTANCE IS LESS THAN 30
    digitalWrite(soundPin, HIGH);
  } else { (distance > 30); {
    digitalWrite(soundPin, LOW);
  }} // Not sure if this is correct, but this line gets rid of any error messages.
  delay(500);
}
```
<img width="300" src="https://github.com/user-attachments/assets/6a141c4a-24a9-4259-8159-a2a2f2843607" />  

Detecting a button press:  
```
const int buttonPin = 2;
int state = 0;

void setup() {
  pinMode(buttonPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  state = digitalRead(buttonPin);
  Serial.print("Button:");
  Serial.println(state);
}
```
<img width="500" src="https://github.com/user-attachments/assets/a567cee2-4651-4560-a8e4-3a036ff44d69" />  

To swap the 1 and 0 output, swap the breadboard positions of green and yellow (input and output nodes?).  

A mini instrument, with 3 buttons and 3 pitches:
```
const int buttonPin1 = 2;
const int buttonPin2 = 4;
const int buttonPin3 = 12;

const int buzzerPin = 8;

int state1 = 0;
int state2 = 0;
int state3 = 0;

void setup() {
  pinMode(buttonPin1, INPUT_PULLUP);
  pinMode(buttonPin2, INPUT_PULLUP);
  pinMode(buttonPin3, INPUT_PULLUP);
  
  Serial.begin(9600);
}

void loop() {
  state1 = digitalRead(buttonPin1);
  state2 = digitalRead(buttonPin2);
  state3 = digitalRead(buttonPin3);

  Serial.print("Button: ");
  Serial.print(state1);
  Serial.print(" ");
  Serial.print(state2);
  Serial.print(" ");
  Serial.println(state3);
  
  if (state1 == 1 && state2 == 1 && state3 == 1){ // IF NO BUTTON IS PRESSED, STOP PLAYING
    noTone(buzzerPin);
  }

  if (state1 == 0) {
    tone(buzzerPin, 200);
  }

  if (state2 == 0) {
    tone(buzzerPin, 300);
  }

  if (state3 == 0) {
    tone(buzzerPin, 400);
  }
}
```
<img width="500" src="https://github.com/user-attachments/assets/a887ccdd-e999-4269-9653-a523d55e1f26" />

This week was very fun, learning to control the output of the program with an input, and learning to play music. I still struggle with adapting the code to fit the task without help, and setting up my own circuit without heavily relying on my own pictured examples and the picture from the slides.  

## 10/11/26 Notes (week 5)

Today we begin learning about movement.  

Servo Motor:  
<img height="300" src="https://github.com/user-attachments/assets/2c255f8b-b6a7-4aa1-b79d-10a10282dcb8" />

Basic servo motor control:
```
`#include <Servo.h>
Servo myservo;

void setup() {
  myservo.attach(9);
}

void loop () {
  myservo.write(0);
  delay(2000);
  myservo.write(180);
  delay(2000);
}
```

Beginning the void loop code with `myservo.write(0);` ensures the motor always begins at the correct position.  

Changing speeds:  
```
#include <Servo.h>
Servo myservo;

void setup() {
  myservo.attach(9);
}

void loop () {
  for (int i=0; i <= 180; i += 1) {
      myservo.write(i);
      delay(10);
  }
  myservo.write(0);
}
```

Control Servo using a potentiometer:
```
#include <Servo.h>
Servo myservo;
const int POT = A0;
int position = 0;
int reading = 0;


void setup() {
  pinMode(POT, INPUT);
  myservo.attach(9);
  Serial.begin(9600);
}

void loop() {
  reading = analogRead(POT);
  Serial.print("Potentiometer: ");
  Serial.println(reading);
  position = map(reading, 0, 1023, 0, 180);
  myservo.write(position);
}
```
<img width="300" src="https://github.com/user-attachments/assets/bb2e3a1b-a982-4b83-bea3-f1eb24c45123" />

Read a Joystick output:
```
const int X = A0;
const int Y = A1;
const int pin2 = 2;

int state = 0;
int readingX = 0;
int readingY = 0;

void setup() {
  pinMode(X, INPUT);
  pinMode(Y, INPUT);
  pinMode(pin2, INPUT_PULLUP);
  Serial.begin(9600);
}

void loop() {
  state = digitalRead(pin2);
  readingX = analogRead(X);
  readingY = analogRead(Y);
  Serial.print("Reading: ");
  Serial.print(readingX);
  Serial.print(" | ");
  Serial.print(readingY);
  Serial.print(", State: ");
  Serial.println(state);
}
```
<img height="200" src="https://github.com/user-attachments/assets/6339c8f5-ace7-4a76-8eec-befa95e0c6e2" /> <img height="200" src="https://github.com/user-attachments/assets/c02259eb-3679-4d70-a4e2-9559ae9508b5" />  
^ Setup and expected output (state `1` = joystick button not pressed)  

‼️ A **double-servo** controller using the Joystick ‼️
```
#include <Servo.h>
Servo myservo;
Servo myservo2;

const int X = A0;
const int Y = A1;
const int pin2 = 2;

int state = 0;
int readingX = 0;
int readingY = 0;
int positionX = 0;
int positionY = 0;

void setup() {
  pinMode(X, INPUT);
  pinMode(Y, INPUT);
  myservo.attach(9);
  myservo2.attach(11);
  Serial.begin(9600);
}

void loop() {
  state = digitalRead(pin2);
  readingX = analogRead(X);
  readingY = analogRead(Y);
  Serial.print("Reading: ");
  Serial.print(readingX);
  Serial.print(" | ");
  Serial.println(readingY);

  positionX = map(readingX, 0, 1023, 0, 180);
  positionY = map(readingY, 0, 1023, 0, 180);
  myservo.write(positionX);
  myservo2.write(positionY);
}
```
<img width="500" src="https://github.com/user-attachments/assets/3550d14a-edf6-4e24-9319-f083478f05b9" />  <img height="300" src="https://github.com/user-attachments/assets/9a09fbc1-5477-4805-a365-c4333ff386fe" />  
`*` code and setup may vary from the slides  

So far this is my favorite lesson, seeing live feedback from the controller translate to movement in real life. I'm also glad the code above worked as intended.  

## 17/11/26 Notes (week 6)  

Stepper motors are very precise (~4000 steps for 360°), with large torque at low speeds.  
- You need to use it with a marching driver & different stepper motors have different specs → different code.  

Code: [Basic Move Degrees](https://github.com/cqx931/techBasics2_2026/blob/main/week6/1_stepper_moveDegrees/1_stepper_moveDegrees.ino)  
<img width="500" src="https://github.com/user-attachments/assets/e1570cc5-a513-4f06-b489-95d7d7838215" />  

`*` power supply not included in the picture

Pausing step motor with touch sensor:
```
#include <CheapStepper.h>
const int touch = 2;
int state = 0;

CheapStepper stepper (8,9,10,11);
const int stepsPerRevolution = 4096;
bool moveClockwise = true;
int stepsLeft = 0; // how many steps are left from the current movement

void setup()
{
  pinMode(touch, INPUT);
  Serial.begin(9600);
  stepper.setRpm(6);  // The default is ~16.25rpm
  stepper.setTotalSteps(stepsPerRevolution); 
}

void loop() {
  stepper.run();
  stepsLeft = stepper.getStepsLeft();
  if (stepsLeft == 0){
    stepper.newMoveDegrees(moveClockwise, stepsPerRevolution/3); // move 120 degrees from current position
  }
  state = digitalRead(touch);
  if (state == 1){
    stepper.stop();
  }
}
```
`*` may or may not be correct, but it works  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/77460d51-71e7-4bbc-a546-141626858892" />  

More efficient code segment for above:  
```
  if (digitalRead(2) == 0) {
    stepper.run();
  } else {
    stepper.stop();
```

Control movement with 2 LED indicators:  
```
#include <CheapStepper.h>
const int touch = 2;
int state = 0;

const int redLED = 5;
const int greenLED = 6;

CheapStepper stepper (8,9,10,11);
const int stepsPerRevolution = 4096;
bool moveClockwise = true;
int stepsLeft = 0;

void setup()
{
  pinMode(touch, INPUT);
  pinMode(redLED, OUTPUT);
  pinMode(greenLED, OUTPUT);
  Serial.begin(9600);
  stepper.setRpm(6);
  stepper.setTotalSteps(stepsPerRevolution); 
}

void loop() {
  state = digitalRead(touch);

  if (state == 1){
    stepper.stop();
    digitalWrite(redLED, 0);
    digitalWrite(greenLED, 0);
  } else {
    stepper.run();
    if (moveClockwise) {
      digitalWrite(redLED, LOW);
      digitalWrite(greenLED, HIGH);
    } else {
      digitalWrite(redLED, HIGH);
      digitalWrite(greenLED, LOW);
    }
  }

  stepsLeft = stepper.getStepsLeft();
  if (stepsLeft == 0){
    moveClockwise = !moveClockwise;
    stepper.newMoveDegrees(moveClockwise, 120);
  } 
}
```
No photo for this.  

## 24/11/26 Notes (week 7)

Today we continue movement with servo motors, stepper motors, and DC Motors.  

Motor Comparison:  
|  | Servos | Stepper Motors | DC Motors |
| --- | --- | --- | --- |
| Control System | no feedback | high precision | precise control |
| Speed and Torque | high torque at low speeds | good at dynamic tasks with speed changes | high speed |
| Applications | low speed, high precision tasks | dynamic, high performance tasks | high speed applications | 

The **front** of a transistor is usually considered the flat side.  
Transistors are used to switch or amplify electrical signals and power.  

<img width="430" src="https://github.com/user-attachments/assets/ccc49754-68ae-4fee-b41c-899e287394d2" />  

**Collector (C)** collects the majority of the charge carriers that are emitted from the emitter.  
**Base (B)** This is the control terminal. A small current or voltage at the base can control a larger current flow between the collector and emitter.  
**Emitter (E)** emits the charge carriers (electrons in an NPN transistor) into the base.  

Spinning DC motor:  
```
const int motor = 3;

void setup() {
  pinMode (motor, OUTPUT);
}

void loop() {
  analogWrite(motor, 200);
  delay(50);
  analogWrite(motor,255);
}
```
<img width="400" alt="IMG_7487" src="https://github.com/user-attachments/assets/ff4f0424-4178-4eb0-9705-d92944ab1d5b" />

Controlling a DC motor with a potentiometer:
```
const int motor = 3;
const int pot = A0;
int reading = 0;
int speed = 0;

void setup() {
  pinMode (motor, OUTPUT);
  pinMode(pot, INPUT);
  Serial.begin(9600);
}

void loop() {
  reading = analogRead(pot);
  Serial.print("Potentiometer: ");
  speed = map(reading, 0, 1023, 0, 255);
  Serial.print(reading);
  analogWrite(motor, speed);
  Serial.print(" | Speed: ");
  Serial.println(speed);
}
```
<img width="400" src="https://github.com/user-attachments/assets/5b156a3e-5e3b-4f00-9e80-dc2d27d43a62" />

Power on or off the DC motor controlled with a potentiometer using a button toggle:  
```
const int motor = 3;
const int pot = A0;
const int button = 7;

int reading = 0;
int speed = 0;
int currentbutton = 0;
int previousbutton = 0;

bool toggle = true;

void setup() {
  pinMode (motor, OUTPUT);
  pinMode(pot, INPUT);
  pinMode(button, INPUT);
  Serial.begin(9600);
}

void loop() {
  reading = analogRead(pot);
  currentbutton = digitalRead(button);

  if (previousbutton == 0 && currentbutton == 1) {
    toggle = !toggle;
  }
  
  if (toggle) {
    speed = map(reading, 0, 1023, 0, 255);
    analogWrite(motor, speed);
  } else {
    digitalWrite(motor, LOW);
    speed = 0;
  }
  
  Serial.print("Potentiometer: ");
  Serial.print(reading);
  Serial.print(" | Speed: ");
  Serial.print(speed);
  Serial.print(" | Button: ");
  Serial.println(currentbutton);
  
  previousbutton = currentbutton;
}
```
<img width="400" src="https://github.com/user-attachments/assets/4999269d-c259-4a2c-8ce7-543adac232cd" />  

## 01/12/26 Notes (week 8)

This week we spent the first half showcasing previous final projects for inspiration for our own projects.  
My current idea is to make a 'wireless' piano, where a hidden ultrasonic sensor detects the distance of pressed keys and plays notes. It would be encased in a box, and hopefully everything can be crafted with card and hot glue.  
I don't want to go for anything too complicated since I am leaving at the end of December.  

Reading humidity and temperature, cooperating with Python:  
```
#include <DHT.h>
const int DHT11_PIN = 7;
DHT dht(DHT11_PIN, DHT11);

void setup(){
  Serial.begin(115200);
  dht.begin();
}

void loop(){
  Serial.print("Temperature = );");
  Serial.print(dht.readTemperature());
  Serial.print(", Humidity = ");
  Serial.println(dht.readHumidity());
  delay(1000);
}
```
<img width="400" alt="IMG_7644" src="https://github.com/user-attachments/assets/62793924-fc44-4303-9fbb-287d3459b4e6" />  

`*` python code not included  

I could not get the blinking code to work :(  

## XX/12/26 Notes (week X)

scientists reveal the hi
