![PCBs](https://user-images.githubusercontent.com/18309909/221389354-a9f9d3f3-68c4-4f77-919b-527b2c4b3c27.png)


# [SOS](https://github.com/amirgagarin/PEEB/tree/Generation1/SOS)
## StoryLine
In this first challenge, students are asked to make a device capable of sending Morse codes, specifically the SOS code, using the electric buzzer.

[Letter](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/Letter%20-%20Studio%202%20-%20ENGR128.pdf)

##Handout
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
* introducing if statements, Analog Read (from ADC), and Serial Communications in Arduino
* 
## [Schematic](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Water.kicad_sch)
## [PCB](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/Water/Water.kicad_pcb)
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
# [] ()
## Storyline

[Letter]()

##Handout
[Handout]()

## Objectives
## [Schematic]()
## [PCB]()
## Example Code

***
# [] ()
## Storyline

[Letter]()

##Handout
[Handout]()

## Objectives
## [Schematic]()
## [PCB]()
## Example Code