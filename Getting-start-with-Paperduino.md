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

***
<div class="table sectionedit2"><table class="inline">
	<tbody><tr class="row0">
		<th class="col0 leftalign"> Image                    </th><th class="col1 leftalign"> Part   </th><th class="col2 leftalign"> Quantity    </th><th class="col3">Value </th>
	</tr>
	<tr class="row1">
		<td class="col0 leftalign"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=attiny85.jpg" class="media" title="attiny85.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=06ffe2&amp;media=attiny85.jpg" class="media" alt="" width="100"></a>    </td><td class="col1 centeralign">  P1    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> ATtiny85  with <strong>bootloader</strong><br></td>
	</tr>
	<tr class="row2">
		<td class="col0 leftalign"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=dil8.jpg" class="media" title="dil8.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=a87866&amp;media=dil8.jpg" class="media" alt="" width="100"></a>        </td><td class="col1 centeralign">  P1    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> DIL 8 socket     </td>
	</tr>
	<tr class="row3">
		<td class="col0 leftalign"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=2.54mm-pin-header-single-row.jpg" class="media" title="2.54mm-pin-header-single-row.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=9800f5&amp;media=2.54mm-pin-header-single-row.jpg" class="mediacenter" alt="" width="100"></a>        </td><td class="col1 centeralign">  P2    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> Pin header 2.54mm 8 + 2 pin     </td>
	</tr>
	<tr class="row4">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=zener-diode.jpg" class="media" title="zener-diode.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=6f6225&amp;media=zener-diode.jpg" class="media" alt="" width="100"></a> </td><td class="col1 centeralign">  D1    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> Diode 1N4148                </td>
	</tr>
	<tr class="row5">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=zener-diode.jpg" class="media" title="zener-diode.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=6f6225&amp;media=zener-diode.jpg" class="media" alt="" width="100"></a> </td><td class="col1 centeralign">  D2,D3  </td><td class="col2 centeralign">   2         </td><td class="col3 leftalign"> Zener diode 3V6                </td>
	</tr>
	<tr class="row6">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=led3mm-green.jpg" class="media" title="led3mm-green.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=664113&amp;media=led3mm-green.jpg" class="media" alt="" width="100"></a> </td><td class="col1 centeralign">  D4   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> LED               </td>
	</tr>
	<tr class="row7">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=led3mm-red.jpg" class="media" title="led3mm-red.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=3e72d4&amp;media=led3mm-red.jpg" class="media" alt="" width="100"></a> </td><td class="col1 centeralign">  D5   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> LED               </td>
	</tr>
	<tr class="row8">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=usb-connector-1x90.jpg" class="media" title="usb-connector-1x90.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=525600&amp;media=usb-connector-1x90.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  J1   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> USB B socket              </td>
	</tr>
	<tr class="row9">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=tactsw.jpg" class="media" title="tactsw.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=b6ae0f&amp;media=tactsw.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  S1   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> TACT Switch              </td>
	</tr>
	<tr class="row10">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=cap-100nf.jpg" class="media" title="cap-100nf.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=01e99d&amp;media=cap-100nf.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  C1   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> Ceramic capacitor 100nF             </td>
	</tr>
	<tr class="row11">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=10uf.jpg" class="media" title="10uf.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=c06fb1&amp;media=10uf.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  C2   </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> El. capacitor 10uF/16V             </td>
	</tr>
	<tr class="row12">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=cfr-50jb-1k5.jpg" class="media" title="cfr-50jb-1k5.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=6c8aa3&amp;media=cfr-50jb-1k5.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  R1,R2,R5   </td><td class="col2 centeralign">   3         </td><td class="col3 leftalign"> Resistor 1k5 - 1500 Ohms            </td>
	</tr>
	<tr class="row13">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=cfr-50jb-22r.jpg" class="media" title="cfr-50jb-22r.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=a176d1&amp;media=cfr-50jb-22r.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 centeralign">  R3,R4   </td><td class="col2 centeralign">   2         </td><td class="col3 leftalign"> Resistor 22 Ohm             </td>
	</tr>
	<tr class="row14">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=jumper.jpg" class="media" title="jumper.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=a86deb&amp;media=jumper.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 leftalign">    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> Jumper             </td>
	</tr>
	<tr class="row15">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=riboncable.jpg" class="media" title="riboncable.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=99c9bf&amp;media=riboncable.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 leftalign">    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> few cm of ribon cable<br>
for example from old PC wires<br>
also other type of wires can be used             </td>
	</tr>
	<tr class="row16">
		<td class="col0"><a href="/web/20140410045506/http://paperduino.eu:80/lib/exe/detail.php?id=parts_needed&amp;media=cable.jpg" class="media" title="cable.jpg"><img src="/web/20140410045506im_/http://paperduino.eu:80/lib/exe/fetch.php?w=100&amp;tok=610ed3&amp;media=cable.jpg" class="mediacenter" alt="" width="100"></a> </td><td class="col1 leftalign">    </td><td class="col2 centeralign">   1         </td><td class="col3 leftalign"> Short USB type A-B cable            </td>
	</tr>
</tbody></table></div>

***
![](https://raw.githubusercontent.com/skyrockprojects/summer-program-2017/master/paperduino/paperduino.jpg)
![](https://raw.githubusercontent.com/skyrockprojects/summer-program-2017/master/paperduino/paperduinotiny-top.png)
![](https://raw.githubusercontent.com/skyrockprojects/summer-program-2017/master/paperduino/paperduinotiny-bottom.png)


### [Burn the Bootloader](https://web.archive.org/web/20160101214950/http://www.paperduino.eu/doku.php?id=burning_bootloader)

from internet archive website. 

There are different ways to burn bootloader to your ATtiny, as the official paperduino website which makes a great demostration by ISP(insystem programmer) programmer & Raspberry Pi. But @Skyrockproject, we are going to use arduino UNO with arduino IDE to burn bootloader and upload our code to ATtiny. You may wonder what is bootloader, IDE... and why?

**Bootloader** 
Bootloader for MCUs(microcontroller unit) is just like operating system for your personal computer, Microcontrollers are usually programmed through a programmer unless you have a piece of firmware in your microcontroller that allows installing new firmware without the need of an external programmer. This is called a bootloader.

**IDE(Integrated Development Environment)**
An integrated development environment (IDE) is a software application that provides comprehensive facilities to computer programmers for software development. An IDE normally consists of a source code editor, build automation tools and a debugger.

Arduino IDE [download](https://www.arduino.cc/en/Main/Software)

Okay, Let's start!

### Configuring Arduino Uno as a ISP

To program the ATtiny85 we need to first set Arduino Uno in ISP mode. Connect your Arduino Uno to the PC. Open Arduino IDE and open the ArduinoISP example file (File -> Examples -> ArduinoISP) and upload it.

### Adding ATtiny85 Support to Arduino IDE

By default Arduino IDE doesn't support ATtiny85 so we should add ATtiny boards to Arduino IDE. Open File -> Preferences and in the Additional Boards Manager URLs give this url https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json.

![](https://hackster.imgix.net/uploads/image/file/50822/2015-06-15%2022_27_58-Edit%20project%20-%20Hackster.io.png?auto=compress%2Cformat&w=680&h=510&fit=max)

After this is done open Tools -> Board -> Board Manager

![](https://hackster.imgix.net/uploads/image/file/50918/2015-06-15%2022_30_32-ArduinoISP%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

After opening Board Manager scroll down the list where it says "attiny by Davis A. Mellis". Click on that and install it.

![](https://hackster.imgix.net/uploads/image/file/50919/2015-06-15%2022_31_02-Boards%20Manager.png?auto=compress%2Cformat&w=680&h=510&fit=max)

After installing now you would be able to see a new entry in the Board menu

![](https://hackster.imgix.net/uploads/image/file/50920/2015-06-15%2022_31_41-ArduinoISP%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

### Connecting ATtiny85 with Arduino Uno

Now with all the above things ready we will start programming the attiny85. Connect the arduino uno to attiny85 using breadboard as below.

Arduino Uno – ATtiny85

    * 5V – Vcc
    * Gnd – Gnd
    * Pin 13 – Pin 2
    * Pin 12 – Pin 1
    * Pin 11 – Pin 0
    * Pin 10 – Reset


**Add a 10uF capacitor between RESET and GND in arduino. This is to avoid arduino from being auto reset when we upload the program to attiny85. If you are using a electrolytic capacitor make sure the anode goes in GND of uno.**

### Burn & upload to ATtiny85

Now back to Arduino IDE. Select ATtiny under Tools -> Board. Then select ATtiny85 under Tools -> Processor. And select 8 MHz (internal) under Tools -> Clock.

![](https://hackster.imgix.net/uploads/image/file/50922/2015-06-15%2022_32_13-ArduinoISP%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

![](https://hackster.imgix.net/uploads/image/file/50937/2015-06-16%2018_47_06-Blink%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

Then make sure Arduino as ISP is selected under Tools -> Programmer

![](https://hackster.imgix.net/uploads/image/file/50923/2015-06-15%2022_32_57-ArduinoISP%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

By default the ATtiny85 runs at 1MHz. To make it to run at 8MHz select Tools -> Burn Bootloader. 

![](https://hackster.imgix.net/uploads/image/file/50936/2015-06-16%2018_16_33-ArduinoISP%20_%20Arduino%201.6.4.png?auto=compress%2Cformat&w=680&h=510&fit=max)

## Now we can start to play and make things to talk!

[Introduction to Arduino](https://github.com/skyrockprojects/summer-program-2017/wiki/Introduction-to-Arduino)

[ArduinoUltraSonicsTheremin](https://github.com/skyrockprojects/intro-music-tech-programming/wiki/ArduinoUltraSonicsTheremin)

