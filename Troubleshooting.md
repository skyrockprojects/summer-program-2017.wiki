## Arduino:
### Arduino IDE doesn't find correct arduino FTDI port
   
![](https://cdn.sparkfun.com/r/600-600/assets/e/2/8/9/6/5186df8ece395f2c69000000.png)

* Try to reinstall FTDI driver [link](https://cdn.sparkfun.com/assets/learn_tutorials/7/4/CDM_v2.12.00_WHQL_Certified.exe) for Windows
   
    OS X 10.9 (Mavericks) or above: Download this [driver](https://cdn.sparkfun.com/assets/learn_tutorials/7/4/FTDIUSBSerialDriver_v2_3.dmg). Locate the file FTDIUSBSerialDriver_v2_3.dmg file that was downloaded to your computer, and double click on it to open \ run it.

    OS X 10.8 (Mountain Lion) or lower: Download this [driver](https://cdn.sparkfun.com/assets/learn_tutorials/7/4/FTDIUSBSerialDriver_v2_2_18.dmg). Locate the file FTDIUSBSerialDriver_v2_2_18.dmg file that was downloaded to your computer, and double click on it to open \ run it.

* Open up the Arduino IDE, and go to ‘Tools -> Serial Port’, if you see the correct port (COM port for windows, /dev/cu.*** for Mac), that's good to go .
