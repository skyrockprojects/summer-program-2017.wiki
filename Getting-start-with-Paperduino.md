### Build Arduino compatible board on piece of paper.

**Paperduino & Paperduino Tiny**

_Paperduino Tiny_ include an ATtiny85 microcontroller and come with USB interface, and original paperduino not which means you need USB FTDI interface for it. 

@Skyrockprojects, we are going to build Paperduino Tiny version. 

**Specification:**
Support for the Arduino IDE 1.0+ (OSX/Win/Linux)
Power via USB or External Source - 5V
Built-in USB (and serial debugging)
6 I/O Pins (2 are used for USB only if your program actively communicates over USB, otherwise you can use all 6 even if you are programming via USB)
8k Flash Memory (about 6k after bootloader)
I2C and SPI (vis USI)
PWM on 3 pins (more possible with Software PWM)
ADC on 4 pins
Power LED and Test/Status LED (on Pin1)

### ATtiny85
datasheet: http://www.atmel.com/images/atmel-2586-avr-8-bit-microcontroller-attiny25-attiny45-attiny85_datasheet.pdf
![](https://cdn.instructables.com/F6V/DMTT/IK77J7SV/F6VDMTTIK77J7SV.MEDIUM.jpg?width=614)

### Parts needed

Please do not put your values of parts here. Maybe other values of resistors, capacitors works in this circuit. Values listed here are tested in many pcs of Paperduino Tiny.
________________________________________________________

***
Part 	 Quantity 	Value
P1 	 1 	        ATtiny85 with bootloader
P1 	 1 	        DIL 8 socket
P2 	 1 	        Pin header 2.54mm 8 + 2 pin
D1 	 1 	        Diode 1N4148
D2,D3 	 2 	        Zener diode 3V6
D4 	 1 	        LED
D5 	 1 	        LED
J1 	 1 	        USB B socket
S1 	 1 	        TACT Switch
C1 	 1 	        Ceramic capacitor 100nF
C2 	 1 	        El. capacitor 10uF/16V
R1,R2,R5 3 	        Resistor 1k5 - 1500 Ohms
R3,R4 	 2 	        Resistor 22 Ohm
	 1 	        Jumper
	 1 	        few cm of ribon cable, also other type of wires can be used
	 1 	        Short USB type A-B cable 

***

_____________________________________________________________



