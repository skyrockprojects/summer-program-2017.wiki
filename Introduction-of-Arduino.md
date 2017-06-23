### 01.   Introduce

This is a system with a potentiometer as input and a LED as output.
Turn over the potentiometer and the LED will get lighter or darker.

### 02. Explain 

a. Every sensor needs power to turn on, also needs grounded to make it circuit. So power come from (a,6) with “+”, and go (a,8) out with “-”.
b. When you turn over the potentiometer, it’ll give you value 0~1023 to Arduino form it’s output pin in the middle(g,7).
c. Once Arduino gets the value, the code will let Arduino make LED get light correspond with the value. And Arduino use digital pin 3(PWM) to control the power so that the LED will have different current to get different light.
d. Before current come through LED, it needs a resistance to prevent too much current come through. Otherwise it might get burned. This also applies in other output components.

### [Voltage, Current, Resistance, and Ohm's Law](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)


