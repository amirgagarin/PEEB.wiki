# [SOS](https://github.com/amirgagarin/PEEB/tree/Generation1/SOS)
### Story Line:
In this first challenge, students are asked to make a device capable of sending Morse codes, specifically the SOS code, using the electric buzzer.
### Objectives:
The SOS kit's objectives are:
* Introducing LED, Resistor, and electrical buzzer components
* Measuring current and voltage using a multimeter
* Introducing current and voltage divider circuits using resistors.
* Teaching the basics of Arduino programming, including controlling outputs, to the students.


### [Schematic](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/SOS.kicad_sch):

### [PCB](https://github.com/amirgagarin/PEEB/blob/c0790c20750315e7e8baf2559e76c014fb04dd57/SOS/SOS.kicad_pcb):

### Example Code:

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
