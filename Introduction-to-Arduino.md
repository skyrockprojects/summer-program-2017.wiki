![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/System_Potentiometer_LED.jpeg)     

### Table of contents:

[1. Introduction](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#1-introduce)    
 * [1.1 Explanation](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#11-explanation)    
 * [1.2 What is Arduino?](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#12-what-is-arduino)     

[2. Safety Principles](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#2-safety-principles)

[3. Circuitry Principles](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#3-circuitry-principles)

[4. Step-by-Step Explanation & Building of New Model](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#4-step-by-step-explanation--building-of-new-model)

* [4.1 Step 1. Prepare the Arduino and board](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#41-step-1-prepare-the-arduino-and-board)
* [4.2 Step 2. Place the button](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#42-step-2-place-the-button)
* [4.3 Step 3. Link voltage 5V to “+”](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#43-step-3-link-voltage-5v-to-)
* [4.4 Step 4. Link ground to “-”](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#44-step-4-link-ground-to--)
* [4.5 Step 5. Link voltage to push button](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#45-step-5-link-voltage-to-push-button)
* [4.6 Step 6. Place **Resistor**](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#46-step-6-place-resistor)
* [4.7 Step 7. Link push button to digital pin2](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#47-step-7-link-push-button-to-digital-pin2)
* [4.8 Step 8. Add code](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#48-step-8-add-code)
* [4.9 Step 9. Run the code](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#49-step-9-run-the-code)    

[5. Extended reading](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#5-extended-reading)

---

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/01.%20System_Potentiometer_LED.png)
### 1. Introduction
This is a system with a potentiometer as input and a LED as output.  
Turn the potentiometer and the LED will get lighter or darker.


#### 1.1 Explanation

 * Every sensor needs to receive a live **electronic signal** (e.g. **voltage and current**) to turn on and to be **grounded** to make it a stable circuit. In the above diagram, the electronic signal enters **in** (a6) with “+”, and is grounded (a8) **out** with “-”.   
 * When you turn the potentiometer, the Arduino receives an electrical signal back from the potentiometer’s output pin (g7) it which is converted to a value between 0-1023.   
 * Once Arduino gets the value, our Arduino program code will digitally transmit the value to send electronic signals to the LED light which correspond with the value. When the value is converted back to analog electronic signal, we use digital pin 3 (PWM) to control the current to produce different lighting. (Note: PWM is for pulse width modulation – see the resources for further explanation).   
 * Before the current reaches the LED, it needs a resistance to limit the current (slow the flow of electrical charge). Otherwise it may overheat and burn out. This also applies to other output components.    

#### 1.2 What is Arduino?    
    
![](http://www.jameco.com/Jameco/workshop/circuitnotes/CN-arduino-uno-fig1-enlarge.jpg)
---
 
### 2. Safety Principles
 * Keep the table, all parts and yourself dry!   
 * **Always** use USB power unless it’s absolutely necessary to use wall power (USB voltage is much lower and thus less shocking!)   
 * **Always** unplug the power when touching, building or changing circuits   

---
 
### 3. Circuitry Principles
 * A **row** shares the same current, like (a6) to (e6), but the DIP (the ‘bridge’ in the middle) makes it so the two halves do not share the same current. Thus, (f6) of our potentiometer does not receive the voltage of (a6).    
 * “+” and “-” columns share the same voltages, and these can be connected to **rows** by jumper cables so that the rows then receive current (see “a”).    
 * We need to be sure that every sensor’s and component’s positive pin and negative pin receives the correct voltage and current. Or some of them might not work, and even if they do work, they may burn out.    
 * [Voltage, Current, Resistance, and Ohm's Law](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law)    
 * [Breadboard](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard)'s diagram:    
![](http://douglaslee.com/wp-content/uploads/2014/07/Breadboard-diagram-labeled.jpg)

---
 
### 4. Step-by-Step Explanation & Building of New Model
 * Choose sensors for input and output.    
 * Understand the sensors’ pins? Which are inputs and which are outputs? Which pin is positive or negative?    

#### Let’s start with a **push button**:    

#### 4.1 Step 1. Prepare the Arduino and board   
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%201.png)    
#### 4.2 Step 2. Place the button    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%202_0.png)     

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%202_1.png) | Button 
----- | ----- 
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%202_2.png) | Because the push button’s design works as picture, it's best to place in the middle over the DIP.

#### 4.3 Step 3. Link voltage 5V to “+”   
Then the left side column “+” will be 5V. 3.3V is fine, but normally we use 5V.       
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%203.png)    
#### 4.4 Step 4. Link ground to “-”    
Then left side column “-” will be grounded.      
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%204.png)
#### 4.5 Step 5. Link voltage to push button    
And because of push button’s character so that the whole row 6 is 5V.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%205.png)
#### 4.6 Step 6. Place **Resistor**    
We need to be aware that there can be variance in electronic signals and “noise” that interfere with and within electronic circuits. This can cause unwanted and even dangerous changes in the electronic signal. To control this we’ll add **resistors** to reduce current flow, divide voltages, and [more](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DG_i1ZhadTa0&h=ATNmdBe14rulTrVGFpUQTz43hp8MayMDjIKdEHIaELNKZAYXG4tGZ8KSafpCT3CyF0AglcF5N9hwnSLaBHDsfj8RcnbzEQ0WfDXHr8geyXYkUNK37CYge1LFfVeBK8ksB8qOTeW6kBqRWeu13eE3H1KNLjsapiY).    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/flow_thru_res-complete.gif)    
In this case, we place the resistor in order to reduce noise at the push button’s negative pin.     
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%206.png)    

#### 4.7 Step 7. Link push button to digital pin2     
To receive current when button pressed.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%207.png)
#### 4.8 Step 8. Add code     
* [Download](https://www.arduino.cc/en/Main/Software) and install Arduino IDE (Chose one and "JUST DOWNLOAD")    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%208_1.png)    
* Copy and Paste the code:     
```processing
int sensorValue;    
int brightness;     
int sensorPin = A0;     
int LED = 3;     

void setup() {    
  pinMode(sensorPin, INPUT);    
  pinMode(LED, OUTPUT);    
  Serial.begin(9600);    
}    
    
void loop() {    
  sensorValue = analogRead(sensorPin);    
  brightness = sensorValue / 4;    
  Serial.println(brightness);    
  analogWrite(LED, brightness);    
  delay(100);    
    
}    
```         

#### 4.9 Step 9. Run the code   
 * Use USB to connect Arduino and computer.And then chose port to link it.    
![](http://www.adrianglasser.com/EnVisionWorkshop/images/topic06_tools_port.jpg)    
 * ![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%208_3.png)Upload and Run.    
 * Save it. Otherwise, it wouldn't works.    
 * ![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%208_4.png)Open serial monitor to read the data.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/01%20Intro/Assets/step%208_2.png)
### 5. Extended Reading
[What is a Circuit?](https://learn.sparkfun.com/tutorials/what-is-a-circuit)    
[How to Use a Breadboard](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard)    
[Resistors](https://learn.sparkfun.com/tutorials/resistors)