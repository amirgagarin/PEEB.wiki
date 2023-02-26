![PCBs](https://user-images.githubusercontent.com/18309909/221389354-a9f9d3f3-68c4-4f77-919b-527b2c4b3c27.png)


# [SOS](https://github.com/amirgagarin/PEEB/tree/Generation1/SOS)
![SOS shield](https://user-images.githubusercontent.com/18309909/221390926-8c057fb4-69cb-4daf-82c1-bae47a926ff6.png)

## StoryLine
In this first challenge, students are asked to make a device capable of sending Morse codes, specifically the SOS code, using the electric buzzer.

[Letter](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/Letter%20-%20Studio%202%20-%20ENGR128.pdf)

## Handout
[Handout](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/Handout%20-%20Studio%202%20-%20ENGR128.docx)

## Objectives
* Introducing LED, Resistor, and electrical buzzer components
* Measuring current and voltage using a multimeter
* Introducing current and voltage divider circuits using resistors.
* Teaching the basics of Arduino programming, including controlling outputs, to the students.


## [Schematic](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/SOS.kicad_sch)
![image](https://user-images.githubusercontent.com/18309909/221389299-4f92eeca-e7b4-4eae-9d33-761a6591ea70.png)

## [PCB](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/SOS.kicad_pcb)
![image](https://user-images.githubusercontent.com/18309909/221389386-6300ef30-ed80-4740-912a-85542dcaacd7.png)

## Example Code
```
void setup()
{ 
pinMode(1, OUTPUT); 
} 
void loop() {
 digitalWrite(1, HIGH);
 delay(3000);
 digitalWrite(1, LOW);
 delay(3000);
}
```

***
# [Water](https://github.com/amirgagarin/PEEB/tree/Generation1/Water)
![water shield](https://user-images.githubusercontent.com/18309909/221390869-48fa2810-3da6-45e2-ae9d-69d0d609cf07.png)

## Storyline
In this challenge, students are asked to make a device capable of managing the water level in a tank.

[Letter](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Letter%20-%20Water%20management.pdf)

## Handout
[Handout](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Handout%20-%20Studio%203%20-%20ENGR128.docx)

## Objectives
* Introducing Reed sensor, push switch, and water level sensor.

* Teaching conditional statements, Analog Read (from ADC), and Serial Communications in Arduino

## [Schematic](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Water.kicad_sch)
![image](https://user-images.githubusercontent.com/18309909/221391340-18e24ebb-85a7-4243-95a9-b27ad96ce855.png)

## [PCB](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Water.kicad_pcb)
![image](https://user-images.githubusercontent.com/18309909/221391434-3accd21f-234d-4730-9143-6d4a8996fc06.png)

## Example Code
```
void setup() {
  // initialize serial communication at 9600 baud:
  Serial.begin(9600);
}

void loop() {
  // read the analog value from A0:
  int analogValue = analogRead(A0);

  // send the analog value over serial:
  Serial.println(analogValue);

  // delay for a short period of time to avoid flooding the serial port:
  delay(100);
}
```
***



# [Safety](https://github.com/amirgagarin/PEEB/tree/Generation1/Safety)
![safety shield](https://user-images.githubusercontent.com/18309909/221391064-6705ab7b-25f3-40c0-82c2-282791c4f5f5.png)
## Storyline

# TODO


##Handout
[Handout](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Safety/Handout%20-%20Studio%204%20-%20ENGR128.docx)

## Objectives
* introducing While loop in Arduino
* introducing Servo motor, potentiometer, Touch sensor, and HC-04 (Ulterosonic) sensor
## [Schematic](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Safety/Safety.kicad_sch)
![image](https://user-images.githubusercontent.com/18309909/221392064-a5eb6333-cd17-45a2-868e-63345d7b62ef.png)


## [PCB](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Safety/Safety.kicad_pcb)
![image](https://user-images.githubusercontent.com/18309909/221392050-d9649ca0-f51a-49fe-ba0e-1fd94b500a28.png)


## Example Code
Distance measurement:
```
const int trigPin = 5;  // define the trig pin
const int echoPin = 6;  // define the echo pin

void setup() {
  // initialize the serial communication
  Serial.begin(9600);
  
  // initialize the trig pin as an output
  pinMode(trigPin, OUTPUT);
  
  // initialize the echo pin as an input
  pinMode(echoPin, INPUT);
}

void loop() {
  // send a 10 microsecond pulse to the trig pin to start a measurement
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  // measure the duration of the pulse from the echo pin
  long duration = pulseIn(echoPin, HIGH);
  
  // calculate the distance in centimeters
  float distance = duration * 0.034 / 2;
  
  // send the distance to the serial monitor
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");
  
  // wait for a short period of time before taking another measurement
  delay(500);
}
```
Controling a servo motor: 
```
#include <Servo.h>  // include the Servo library

const int servoPin = 9;    // define the servo pin
const int potPin = A2;     // define the potentiometer pin
Servo servo;               // create a servo object

void setup() {
  // initialize the serial communication
  Serial.begin(9600);
  
  // attach the servo to the servo pin
  servo.attach(servoPin);
  
  // set the initial position of the servo to 90 degrees
  servo.write(90);
}

void loop() {
  // read the position of the potentiometer and map it to a servo angle
  int potValue = analogRead(potPin);
  int servoAngle = map(potValue, 0, 1023, 0, 180);
  
  // move the servo to the mapped angle
  servo.write(servoAngle);
  
  // wait for a short period of time before updating the position again
  delay(15);
}

```
***

# [Food](../PEEB/tree/Generation1/Food)
![food shield](https://user-images.githubusercontent.com/18309909/221391066-9ffd0120-3621-4314-adfd-a03fb3fed089.png)
## Storyline
# TODO

[Letter]()

##Handout
[Handout]()
# TODO

## Objectives
# TODO

## [Schematic]()
![image](https://user-images.githubusercontent.com/18309909/221392281-47593616-daec-43ec-bad7-100c1252a404.png)

## [PCB]()
![image](https://user-images.githubusercontent.com/18309909/221392098-4e43ee1d-4469-43ac-bf0c-deceb96300f5.png)

## Example Code