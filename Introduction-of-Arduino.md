![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/System_Potentiometer_LED.jpeg)     

### Table of contents:

[1. Introduce](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#1-introduce)

[2. Safety Principles](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#2-safety-principles)

[3. Circuitry Principles](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#3-circuitry-principles)

[4. Step-by-Step Explanation & Building of New Model](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#4-step-by-step-explanation--building-of-new-model)

* [4.1 Step 1. Prepare the Arduino and board](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#41-step-1-prepare-the-arduino-and-board)
* [4.2 Step 2. Place the button](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#42-step-2-place-the-button)
* [4.3 Step 3. Link voltage 5V to “+”](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#43-step-3-link-voltage-5v-to-)
* [4.4 Step 4. Link ground to “-”](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#44-step-4-link-ground-to--)
* [4.5 Step 5. Link voltage to push button](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#45-step-5-link-voltage-to-push-button)
* [4.6 Step 6. Place **Resistor**](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#46-step-6-place-resistor)
* [4.7 Step 7. Link push button to digital pin2](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#47-step-7-link-push-button-to-digital-pin2)
* [4.8 Step 8. Add code](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#48-step-8-add-code)
* [4.9 Step 9. Run the code](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-of-Arduino#49-step-9-run-the-code)

---

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/01.%20System_Potentiometer_LED.png)
### 1. Introduce
This is a system with a potentiometer as input and a LED as output.  
Turn the potentiometer and the LED will get lighter or darker.


#### Explain 

a. 	Every sensor needs to receive a live **electronic signal** (e.g. **voltage and current**) to turn on and to be **grounded** to make it a stable circuit. In the above diagram, the electronic signal enters **in** (a6) with “+”, and is grounded (a8) **out** with “-”.   
b. 	When you turn the potentiometer, the Arduino receives an electrical signal back from the potentiometer’s output pin (g7) it which is converted to a value between 0-1023.   
c. 	Once Arduino gets the value, our Arduino program code will digitally transmit the value to send electronic signals to the LED light which correspond with the value. When the value is converted back to analog electronic signal, we use digital pin 3 (PWM) to control the current to produce different lighting. (Note: PWM is for pulse width modulation – see the resources for further explanation).   
d.	Before the current reaches the LED, it needs a resistance to limit the current (slow the flow of electrical charge). Otherwise it may overheat and burn out. This also applies to other output components.   

---
 
### 2. Safety Principles
a.	Keep the table, all parts and yourself dry!   
b.	**Always** use USB power unless it’s absolutely necessary to use wall power (USB voltage is much lower and thus less shocking!)   
c.	**Always** unplug the power when touching, building or changing circuits   

---
 
### 3. Circuitry Principles
a.	A **row** shares the same current, like (a6) to (e6), but the DIP (the ‘bridge’ in the middle) makes it so the two halves do not share the same current. Thus, (f6) of our potentiometer does not receive the voltage of (a6).    
b.	 “+” and “-” columns share the same voltages, and these can be connected to **rows** by jumper cables so that the rows then receive current (see “a”).    
c.	We need to be sure that every sensor’s and component’s positive pin and negative pin receives the correct voltage and current. Or some of them might not work, and even if they do work, they may burn out.    
d.  	[Voltage, Current, Resistance, and Ohm's Law](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)

---
 
### 4. Step-by-Step Explanation & Building of New Model
a.	Choose sensors for input and output.    
b.	Understand the sensors’ pins? Which are inputs and which are outputs? Which pin is positive or negative?    
c.	Let’s start with a **push button**:    

#### 4.1 Step 1. Prepare the Arduino and board    
#### 4.2 Step 2. Place the button    
#### 4.3 Step 3. Link voltage 5V to “+”    
#### 4.4 Step 4. Link ground to “-”    
#### 4.5 Step 5. Link voltage to push button    
#### 4.6 Step 6. Place **Resistor**    
#### 4.7 Step 7. Link push button to digital pin2     
#### 4.8 Step 8. Add code     
#### 4.9 Step 9. Run the code     
 
