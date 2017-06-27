### Introduce
This is a system with a potentiometer as input and a LED as output.  
Turn the potentiometer and the LED will get lighter or darker.

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/01.%20System_Potentiometer_LED.png)


### Explain 

a. 	Every sensor needs to receive a live **electronic signal** (e.g. **voltage and current**) to turn on and to be **grounded** to make it a stable circuit. In the above diagram, the electronic signal enters **in** (a6) with “+”, and is grounded (a8) **out** with “-”.   
b. 	When you turn the potentiometer, the Arduino receives an electrical signal back from the potentiometer’s output pin (g7) it which is converted to a value between 0-1023.   
c. 	Once Arduino gets the value, our Arduino program code will digitally transmit the value to send electronic signals to the LED light which correspond with the value. When the value is converted back to analog electronic signal, we use digital pin 3 (PWM) to control the current to produce different lighting. (Note: PWM is for pulse width modulation – see the resources for further explanation).   
d.	Before the current reaches the LED, it needs a resistance to limit the current (slow the flow of electrical charge). Otherwise it may overheat and burn out. This also applies to other output components.   
 
### Safety Principles
a.	Keep the table, all parts and yourself dry!   
b.	**Always** use USB power unless it’s absolutely necessary to use wall power (USB voltage is much lower and thus less shocking!)   
c.	**Always** unplug the power when touching, building or changing circuits   

### Circuitry Principles
a.	A **row** shares the same current, like (a6) to (e6), but the DIP (the ‘bridge’ in the middle) makes it so the two halves do not share the same current. Thus, (f6) of our potentiometer does not receive the voltage of (a6).    
b.	 “+” and “-” columns share the same voltages, and these can be connected to **rows** by jumper cables so that the rows then receive current (see “a”).    
c.	We need to be sure that every sensor’s and component’s positive pin and negative pin receives the correct voltage and current. Or some of them might not work, and even if they do work, they may burn out.    
d.  	[Voltage, Current, Resistance, and Ohm's Law](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)

### Step-by-Step Explanation & Building of New Model
a.	Choose sensors for input and output.    
b.	Understand the sensors’ pins? Which are inputs and which are outputs? Which pin is positive or negative?    
c.	Let’s start with a **push button**:    

| Steps   | Picture       | Detail  |
| --------|:-------------:| -------------
| Step1 | ![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%201.png)|Prepare the Arduino and board.|
| Step2 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%202_0.png)|So it's best to use when placed in the middle over the DIP.|
| Step3 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%203.png)|Link voltage 5V to “+”.Then the left side column “+” will be 5V. 3.3V is fine, but normally we use 5V.|
| Step4 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%204.png)|Link ground to “-” Then left side column “-” will be grounded.|
| Step5 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%205.png)|Link voltage to push button.And because of push button’s character so that the whole row 6 is 5V.|
| Step6 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%206.png)|Place **Resistor** |
| Step7 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%207.png)|Link push button to digital pin2 to receive current when button pressed.|
| Step8 |![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%208.png)|Add code|
| Step9 | are neat      |Running the code|








