# SOS
### Story Line

### Objectives
the SOS kit's objectives are:
* Introducing LED,Resistor, and electrical buzzer components
* Measuring current and voltage using a multimeter
* Introducing current and voltage divider circuits using resistors.
* Teaching the basics of Arduino programming, including controlling outputs, to the students.


### The Sheild
#### Schematic
#### PCB
#### Example Code:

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