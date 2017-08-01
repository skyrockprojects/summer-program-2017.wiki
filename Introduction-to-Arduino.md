![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/System_Potentiometer_LED.jpeg)     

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
* [4.10 TrafficLight Crossroad](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#410-trafficlight-crossroad)    

[5. Extra Sensors](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#5-extra-sensors)    

[6. Extended reading](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#5-extended-reading)    

[7. How to Connect Arduino to p5.js](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino#6-how-to-connect-arduino-to-p5js)    

---

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/01.%20System_Potentiometer_LED.png)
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
(picture Arduino from http://www.jameco.com/ )    

[Offical Page](https://www.arduino.cc/en/Guide/Introduction)

[List of common microcontrollers](https://en.wikipedia.org/wiki/List_of_common_microcontrollers)

Arduino is an open source, computer hardware and software company, project, and user community that designs and manufactures single-board microcontrollers and microcontroller kits for building digital devices and interactive objects that can sense and control objects in the physical world. The project's products are distributed as open-source hardware and software, which are licensed under the GNU Lesser General Public License (LGPL) or the GNU General Public License (GPL),[1] permitting the manufacture of Arduino boards and software distribution by anyone. Arduino boards are available commercially in preassembled form, or as do-it-yourself kits.

Arduino board designs use a variety of microprocessors and controllers. The boards are equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits. The boards feature serial communications interfaces, including Universal Serial Bus (USB) on some models, which are also used for loading programs from personal computers. The microcontrollers are typically programmed using a dialect of features from the programming languages C and C++. In addition to using traditional compiler toolchains, the Arduino project provides an integrated development environment (IDE) based on the Processing language project.

further details and other arduino families [link](https://en.wikipedia.org/wiki/Arduino)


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
(picture Breadboard from http://douglaslee.com )    

---
 
### 4. Step-by-Step Explanation & Building of New Model
 * Choose sensors for input and output.    
 * Understand the sensors’ pins? Which are inputs and which are outputs? Which pin is positive or negative?    

#### Let’s start with a **push button**:    

#### 4.1 Step 1. Prepare the Arduino and board   
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%201.png)    
#### 4.2 Step 2. Place the button    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_0.png)     

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_1.png) | Button 
----- | ----- 
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_2.png) | Because the push button’s design works as picture, it's best to place in the middle over the DIP.    

(picture Breadboard from http://ops.ieeebruins.org )    

#### 4.3 Step 3. Link voltage 5V to “+”   
Then the left side column “+” will be 5V. 3.3V is fine, but normally we use 5V.       
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%203.png)    
#### 4.4 Step 4. Link ground to “-”    
Then left side column “-” will be grounded.      
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%204.png)
#### 4.5 Step 5. Link voltage to push button    
And because of push button’s character so that the whole row 6 is 5V.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%205.png)
#### 4.6 Step 6. Place **Resistor**    
We need to be aware that there can be variance in electronic signals and “noise” that interfere with and within electronic circuits. This can cause unwanted and even dangerous changes in the electronic signal. To control this we’ll add **resistors** to reduce current flow, divide voltages, and [more](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DG_i1ZhadTa0&h=ATNmdBe14rulTrVGFpUQTz43hp8MayMDjIKdEHIaELNKZAYXG4tGZ8KSafpCT3CyF0AglcF5N9hwnSLaBHDsfj8RcnbzEQ0WfDXHr8geyXYkUNK37CYge1LFfVeBK8ksB8qOTeW6kBqRWeu13eE3H1KNLjsapiY).    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/flow_thru_res-complete.gif)    
(gif from http://nolatlabs.com)    
In this case, we place the resistor in order to reduce noise at the push button’s negative pin.     
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%206.png)    

#### 4.7 Step 7. Link push button to digital pin2     
To receive current when button pressed.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%207.png)
#### 4.8 Step 8. Add code     
* [Download](https://www.arduino.cc/en/Main/Software) and install Arduino IDE (Chose one and "JUST DOWNLOAD")    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%208_1.png)    

(picture from https://www.arduino.cc/ )     

* Copy and Paste the code:     
```processing
int buttonPin = 2;
int LED = 3;

void setup() {
  pinMode(buttonPin, INPUT);
  pinMode(LED, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    Serial.println("OFF");
    digitalWrite(LED, LOW);
  } 
  else if (digitalRead(buttonPin) == HIGH) {
    Serial.println("ON");
    digitalWrite(LED, HIGH);    
  }
  delay(100);
}    
```         

#### 4.9 Step 9. Run the code   
 * Use USB to connect Arduino and computer.And then chose port to link it.    
![](http://www.adrianglasser.com/EnVisionWorkshop/images/topic06_tools_port.jpg)    
(picture from http://www.adrianglasser.com )     
 * ![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%208_3.png)Upload and Run.    
 * Save it. Otherwise, it wouldn't works.    
 * ![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%208_4.png)Open serial monitor to read the data.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%208_2.png)    

#### 4.10 TrafficLight Crossroad    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/TrafficLight_Crossroad.png)    

### 5. Extra Sensors    
#### 5.1 Photoresist
![](https://skyrockprojects.sharepoint.com/sites/Projects/_layouts/15/guestaccess.aspx?guestaccesstoken=oAFrAms8SPaTjxORlsIYyDtlYVxkZUKD4bZzskq1%2fLg%3d&docid=2_19026e8d45a854f4fa1b5cd801f27a749&rev=1)

### 6. Extended Reading
[What is a Circuit?](https://learn.sparkfun.com/tutorials/what-is-a-circuit)    
[How to Use a Breadboard](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard)    
[Resistors](https://learn.sparkfun.com/tutorials/resistors)    
[Add Ohms](https://www.youtube.com/user/AddOhms)    

### 7. How to Connect Arduino to p5.js
This section discusses how one can use Arduino with p5.js to create graphics which you can interact with. If you are not familiar with p5.js, please refer to [this link](https://github.com/skyrockprojects/p5js-intro/wiki/Introduction-to-p5.js).

Quoting from [ITP Physical Computing Site](https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-serial-input-to-the-p5-js-ide/#Running_P5serialserver_in_commandline):
> Running P5.serialserver in commandline

> The P5.serialcontrol app runs P5.serialserver with a GUI wrapped around it. If you don’t want to use the p5.serialcontrol GUI, you can install p5.serialserver on the command line.  P5.serialserver uses the node.js programming environment to create the serial-to-webSocket server that allows you to connect your sketch to the serial port. If you’re interested in learning to write your own serial-to-webSocket server, you can see the Serial Communication with Node.js lab. In that lab, you’ll write your own serial-to-webSocket server.

> You will need to install node.js on your computer to use p5.serialserver on the command line. Download the version for your operating system from nodejs.org and install it as you would any other application. Then open a command line interface (Terminal on OSX, Windows Powershell on Windows) and install P5.serialserver by typing the following:

> sudo npm install -g p5.serialserver

> The installer will ask for your password, because it’s installing serialserver globally, for all users. Windows users will not need sudo at the beginning of the command. Once the server is successfully installed, you can run it by typing

> p5serial

> You’ll see the following message:

> p5.serialserver is running

> You won’t see much else unless there’s a problem, but the program is running. To quit it, type control-C.

Once you have the server running, follow the below steps:
* Include ```p5.serialport.js``` file in your library and add a line in your ```index.html``` file to point to it
* Add the following piece of code to read data from arduino:
```javascript
var serial;   //use                         // variable to hold an instance of the serialport library
var options = {baudrate: 9600};  //use    // set baudrate to 9600; must match Arduino baudrate
var inData;

function setup() {
     createCanvas(400, 300);
     serial = new p5.SerialPort(); //use
     serial.on('data', serialEvent); //use
     serial.on('error', serialError); //use

     serial.open("/dev/cu.usbmodem1411");   serial.clear(); //use
}

function serialEvent() { // use
  var inByte = serial.read();
  inData = inByte;
  console.log(inData);
}

function serialError(err) { //use
  console.log('Something went wrong with the serial port.');
  console.log(err);
}
```
* Create a short program in Arduino SDK and write a few lines to the serial port.

If everything goes well, you should see the content from Arduino being printed out to the console by p5.js.