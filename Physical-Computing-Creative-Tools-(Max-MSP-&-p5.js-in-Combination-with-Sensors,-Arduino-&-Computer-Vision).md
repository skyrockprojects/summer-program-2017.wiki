![](https://github.com/skyrockprojects/intro-music-tech-programming/blob/master/assets/max0.png)

<b>Table of Contents</b>

1. Overview of Creative Tools
2. [Getting Started with Max MSP](https://github.com/skyrockprojects/summer-program-2017/wiki/Creative-Tools-(Combining-Sensors,-Arduino,-CV,-Max-MSP-&-p5.js)#getting-started-with-max-msp)
3. [Max MSP, Arduino & Ultrasonic Sensors](https://github.com/skyrockprojects/summer-program-2017/wiki/Physical-Computing-Creative-Tools-(Max-MSP-&-p5.js-in-Combination-with-Sensors,-Arduino-&-Computer-Vision)#max-msp-arduino--ultrasonic-sensors)
4. [p5.js & Computer Vision](https://github.com/skyrockprojects/summer-program-2017/wiki/Physical-Computing-Creative-Tools-(Max-MSP-&-p5.js-in-Combination-with-Sensors,-Arduino-&-Computer-Vision)#p5js--computer-vision)
 
### Overview of Physical Computing Creative Tools

Welcome to the summer-program-2017 for Creative Tools!

We will generally be modifying examples from our workshop instructors, or helping you realize your ideas, so <b>don't worry</b> if you don't understand everything that is happening in these programs! <b>Our goal is to focus on the specific parts of the programs that can do the things we want them to do, and understand those.</b> 

Resources for learning these programs inside and out will be posted at the bottom of this document for you to follow up on. <b>SOME ADVICE: Use the help files for objects - they are often extremely HELPful. The tutorials that come with Max are also very good, but it's best to search for tutorials with an idea in mind (e.g. I want to make a cool reverb.. I want to make glitchy visuals.. etc.).</b> Otherwise the tutorials are endless.. trust me!

### Getting Started with Max MSP

Max is a pretty powerful visual programming language, meaning we can create, connect and pass data through visual objects. It is excellent for sound, visuals and controlling things. In a Max MSP program - called a "patch" - each object represents a bunch of code which can do different things to the data we give it, all depending on what "instructions" and parameters we give the object. So let's dive in.. download or copy and past [this patch](https://github.com/skyrockprojects/intro-music-tech-programming/blob/master/01-intro-max-additive-synthesis/00-additive_synthesis_ex0.maxpat) into a new Max MSP patcher.

Here are some essential commands
 * __press "n"__ for a new object (type the name into the box)
 * __press "m"__ for a new message (to send messages to objects)
 * __press "c"__ for a new comment (so other people can understand your patch)
 * __press "i"__ for a new integer box
 * __press "f"__ for a new float (decimal number) box
 * __press alt-click__ (or ctrl-click & select from menu) for an object's help file (VERY USEFUL!)
 * __hover cursor over right edge of object to access lists of messages and attributes (ALSO VERY USEFUL!)
 * __select object and press cmnd-i for its inspector 

The first thing we'll do is simply see if the patch works. Click the "speaker" to turn it on (this is called an [ezdac~] object, and what this does is turn digital signal into analog signal - sound!).

And what do we hear? Nothing.. why? Two reasons: One, we can only hear sound from around 20hz to 20000hz (and best below 4000hz). Two, we can't hear anything if there is no amplitude. Go to the [cycle~] object and change the number box above it to any number between 110 and 4000. Now go to the [*~] object and slowly increase its float number box from 0. to 1. (Note: don't go over 1 - it will cause "clipping" and sound bad as its too loud for the computer).

### Max MSP, Arduino & Ultrasonic Sensors

Great - so we have our first working Max MSP patch, a very basic synthesizer. Now it's time to look at some ways we can use this program with physical computing. Let's take out the basic ultrasonic sensors circuit we built in the [Intro to Arduino & Paperduino](https://github.com/skyrockprojects/intro-music-tech-programming/wiki/ArduinoUltraSonicsTheremin)

And now let's download and install the "newping" library following the directions [here](http://playground.arduino.cc/Code/NewPing). Since this circuit and Arduino program simply streams us data, we can do whatever we like with it. Therefore, we'll use this data to control two separate Max Msp patches: one for sound and one for visuals! Verify and upload the Arduino program, and open the Serial Monitor to be sure the sensors are sending data as expected. Now open this new Max MSP [patch](https://github.com/skyrockprojects/intro-music-tech-programming/blob/master/04-digi_theremin_vid_slicer/01-digiInst1stConnect.maxpat)

In the Max patch, turn on the sound button object [ezdac] and double click on the [p theremin] object. What you now see is another patch, called a "subpatch". This is a good way to separate parts of your main patch and keep things organized. By now we should hear some sound, and by putting your hand close to the sensor and away again the sound should be oscillating up and down. Cool! It works, but it also seems to have some limitations.. look at the subpatch and see if you can understand why it is causing these limitations. Is it just one reason?

This is a good point for us to learn a couple important distinctions and objects. First, we can see that the frequency is "jumping" up and down by increments of roughly 100. This is because of two reasons: 1) the [scale] object is taking our distance range from 0 200 and extending to 200 20000. This means that a minimum distance of 0cm is now the number 200 and the maximum distance of 200 is now 20000, and all numbers between are similarly scaled. 2) We can also see that the [number] box connected to the [scale] object is only showing integers, no decimals. 

Click the [X] toggle to the [gate] object, which will close the connection to the [number] box and open the connection to the [flonum] (float number, or decimal) which will give us decimals. Try again and hear the difference!

Good, but even with these differences, perhaps we want to add more musicality to our sensor instrument. Open the next version of our [patch](https://github.com/skyrockprojects/intro-music-tech-programming/blob/master/04-digi_theremin_vid_slicer/02-digiInstJustIntonationSingle.maxpat)

Here we've introduced two new useful objects called [split] and [expr]. What does this do for us? 

[split] looks a little like [scale], but does not send out new numbers. Instead, it sends out what is called a "bang" message, which simply goes to the next object and instructs it to "do what you do" (but in computer language of course!). So when our distance is between a particular [split] object, it bangs a [message] containing a number to the [expr] object, which multiples the number to get that pitch frequency of the A Major Scale. You can also click any [message] to bang it. Try the sensor with your hand again - should sound much more musical!

Now a little task - open the next [version](https://github.com/skyrockprojects/intro-music-tech-programming/blob/master/04-digi_theremin_vid_slicer/03-digiInstJustIntonationUpperLowerH.maxpat)

You can see now it is set up for two sensors - have a try. Sounds nice and harmonic, but let's change one of the sensors so that it controls amplitude (volume). How will you do this? You have options. Try using some of the objects we previously discussed with [live.gain], [gain] and [~* 1.]. A good idea would be to open the help files of these objects and see what the ranges of their parameters are - be careful with amplitude!

*Additional Challenge: Change the Arduino program so it can receive data from 2 sensors (or just download it if you wish) 

Super, it's a pretty cool patch now, but it's a bit big and sprawling. Plus, what if we want to change scales or the pitch? We'd have to individually change each object and message - that's not so great! We can do better. Open the final [version](https://github.com/skyrockprojects/intro-music-tech-programming/tree/master/04-digi_theremin_vid_slicer/04-digiThereminCollIntonation)

This is a bit more advanced, so we won't go into all the details here, but see that now the patch is neater and we can select scales from a menu and change on the fly! Choose a scale from the [umenu] object and double-click the [coll] - you can see that all of the pitch ratios for the scale are loaded into the [coll] object and passed out to the [expr] object. The [% 7] and [/ 7] objects ensure that each note of the scale is repeated an octave higher or lower, depending on our distance data. Even better is that the number 7 can be automatically changed as well - load the "sruti" scale and see (this is a classical Indian scale with 22 notes).    

Let's be creative ourselves, and either add a new scale or even invent one! Edit one of the scale files in [coll] and save it as a .txt file with a different name. You can add as many pitch ratios as you want, but keep the format (numbers, spacing and ;) exactly the same or it won't work. (Note: if you are wondering why we are using pitch ratios (e.g. 3/2 for a fifth note) instead of whole numbers, see here: https://www.teoria.com/en/articles/temperaments/

We can now use any ratio-based scale system that was ever invented (or yet to be invented) in our program! That's impressive, and we can be happy with this patch as a good one to use and develop further if we wanted. But what if we want to do something something totally different, like control some visuals or videos with our instrument.. can we?

The answer is of course of course. Open the following [patch](https://github.com/skyrockprojects/intro-music-tech-programming/tree/master/04-digi_theremin_vid_slicer/05-digiThereminVidSlicer)

This should look similar to the setup of the other patches, until we look inside the [p theremin] subpatcher. What we see now is a setup to control a video file by separating its sound and visual components. Follow the instructions to load the files and begin testing the sensors. We can now see that the sound and visual elements are decoupled (separated), meaning we can do things like play the video backwards at half-speed but the sound forward at 10x speed!

Yet, if we look below we see there are more effects, and while we can control them with our keyboards, we don't have enough sensors or hands by ourselves to control them simultaneously. Too bad? Not at all. Open the [mira_control] subpatch and you'll see large [slider] objects which also control the effects. Now open the Package Manager from the File tab. Go to Mira and click launch. Connect your phone or tablet to the same internet network as your computer and, on your phone or tablet, go to the http address Mira displays. You can now control these sliders from your phone - in fact anyone can, simultaneously!

### p5.js & Computer Vision

So, we can see there's a lot of potential in the Max programming environment, but let's turn our attention to p5.js and another way of getting 'real world' information into our creative programs - "computer vision". Computer vision is how a computer "sees" an image or video by the data contained in pixels, and optical flow works by comparing the change in pixel values from each frame and the previous frame. For example, imagine we are going to take two pictures of a scene. In the first picture, a man walking is in the left side of the photo. In the second picture, he is further to the right side. For the computer, this means the pixel values of the man has moved from the left in the first picture to the right in the second picture. This is then computed as "optical flow" and the movement is from left to right. Let's try for ourselves.

To do this, we will need to setup a simple server in our terminal. Follow these instructions on downloading and setting up node [credit: ITP NYU](https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-serial-communication-with-node-js/)

Download the [node.js installer](https://nodejs.org/en/) and install it on your computer. Then open your command line terminal. On OSX, open the Terminal app, which can be found in the Applications/Utilities directory. On Windows, go to the start menu and type cmd then press enter to open a window to the command line.

Image: OSX and Windows command line interfaces

If you’ve never used a command line interface, check out this tutorial.  From here on out, you’ll see the command prompt indicated like this:

$ 
Any commands you need to type will follow the $ symbol. The actual command prompt will vary depending on your operating system. On Windows, it’s typically this: >. On most Unix and Linux systems, including OSX, it’s $.

When you’ve installed node.js, type this command at the command prompt to get the version of node that you’re running:

$ node -v
If you installed it correctly, you’ll get a version number like 0.12.7. The node installer should also install the node package manager (npm). You can check that in the same way:

$ npm -v
Once node and npm are in place, you’re ready to create a new project.

Then go to your local download of this p5.js example: 

And change directory to the local directory in terminal: 

>$ cd ../OpticalFlowV3ElemDetect 

Finally start a basic server:

>$ http-server -c-1 -p 8080

And copy and paste the 1st "available on" address in your browser. The program should immediately appear in our browsers. Move your hand or whatever around - we can see lines being drawn for the direction of movement. Looks cool by itself, but this info can be used for even more later! 

Now for our final creative task, challenge or whatever you want to call it - we are going to hide the video and just keep the optical flow by commenting out this section <font color="blue">//img = image(cap, 0, 0, width, height);</font> Instead of having the optical flow data draw lines, let's have it make some other shapes or effects. Be sure you understand how the lines are actually being drawn, and go here to look at implementing some other options: https://p5js.org/reference/#group-Shape

Have fun experimenting! 

<b>Max Resources</b>: 
Every native object (useful for searching for words about what you want to do): https://docs.cycling74.com/max7/vignettes/thesaurus

Odd humor but very intelligent tutorials: https://www.youtube.com/playlist?list=PLD45EDA6F67827497

 
<b>p5.js Resources</b>: 
Now, as for p5.js, you can review its principles and examples here: INSERT LINK

Here's the official site materials - quite useful: https://p5js.org/reference/  
https://p5js.org/tutorials/  
https://p5js.org/examples/





