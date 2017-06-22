Welcome to the summer-program-2017 wiki!

We will generally be modifying examples from our workshop instructors, or helping you realize your ideas, so <b>don't worry</b> if you don't understand everything that is happening in these programs! <b>Our goal is to focus on the specific parts of the programs that can do the things we want them to do, and understand those.</b> 

Resources for learning these programs inside and out will be posted at the bottom of this document for you to follow up on. <b>SOME ADVICE: Use the help files for objects - they are often extremely HELPful. The tutorials that come with Max are also very good, but it's best to search for tutorials with an idea in mind (e.g. I want to make a cool reverb.. I want to make glitchy visuals.. etc.).</b> Otherwise the tutorials are endless.. trust me!

Here we will focus on Max MSP and p5.js, and we'll begin with Max as we already learned a bit about p5.js during the JavaScript Intro. Max is a pretty powerful visual programming language, meaning we can create, connect and pass data through visual objects. It is excellent for sound, visuals and controlling things. In a Max MSP program, called a "patch", each object represents a bunch of code which can do different things to the data we give it, all depending on what "instructions" and parameters we give the object. Anyways, let's dive in.. (if this is your first time, please open Max to a new patch and follow the instructions here: INSERT LINK)

Now that you've set up your first basic program and got some nice sounds out of them, it's time to look at some ways we can use this program with physical computing. Let's take out the basic ultrasonic sensors circuit we built in the Intro to Arduino: (INSERT LINK)

Since this circuit and Arduino program simply streams us data, we can do whatever we like with it. Therefore, we'll use this data to control two separate Max Msp patches: one for sound and one for visuals! Verify and upload the Arduino program and open the Serial Monitor to be sure the sensors are sending data as expected. Now open the Max MSP patch here: (INSERT LINK)

In the Max patch, turn on the sound button object [ezdac] and double click on the [p theremin] object. What you now see is another patch, called a "subpatch". This is a good way to separate parts of your main patch and keep things organized. By now we should hear some sound, and by putting your hand close to the sensor and away again the sound should be oscillating up and down. Cool! It works, but it also seems to have some limitations.. look at the subpatch and see if you can understand why it is causing these limitations. Is it just one reason?

This is a good point for us to learn a couple important distinctions and objects. First, we can see that the frequency is "jumping" up and down by increments of roughly 100. This is because of two reasons: 1) the [scale] object is taking our distance range from 0 200 and extending to 200 20000. This means that a minimum distance of 0cm is now the number 200 and the maximum distance of 200 is now 20000, and all numbers between are similarly scaled. 2) We can also see that the [number] box connected to the [scale] object is only showing integers, no decimals. 

Click the [X] toggle to the [gate] object, which will close the connection to the [number] box and open the connection to the [flonum] (float number, or decimal) which will give us decimals. Try again and hear the difference!

Good, but even with these differences, perhaps we want to add more musicality to our sensor instrument. Open the next version of our patch (INSERT LINK). Here we've introduced two new useful objects called [split] and [expr]. What does this do for us? 

[split] looks a little like [scale], but does not send out new numbers. Instead, it sends out what is called a "bang" message, which simply goes to the next object and instructs it to "do what you do" (but in computer language of course!). So when our distance is between a particular [split] object, it bangs a [message] containing a number to the [expr] object, which multiples the number to get that pitch frequency of the A Major Scale. You can also click any [message] to bang it. Try the sensor with your hand again - should sound much more musical!

Now a little task - open the next version (INSERT LINK)

You can see now it is set up for two sensors - have a try. Sounds nice and harmonic, but let's change one of the sensors so that it controls amplitude (volume). How will you do this? You have options. Try using some of the objects we previously discussed with [live.gain], [gain] and [~* 1.]. A good idea would be to open the help files of these objects and see what the ranges of their parameters are - be careful with amplitude!

Super, it's a pretty cool patch now, but it's a bit big and sprawling. Plus, what if we want to change scales or the pitch? We'd have to individually change each object and message - that's not so great! We can do better. Open the final version (INSERT LINK). This is a bit more advanced, so we won't go into details here, but see that now the patch is neater and we can select scales from a menu and change on the fly!  

 

Now, as for p5.js, you can review its principles and examples here: INSERT LINK



<b>Max Resources</b>: 
Every native object (useful for searching for words about what you want to do): https://docs.cycling74.com/max7/vignettes/thesaurus

Odd humor but very intelligent tutorials: https://www.youtube.com/playlist?list=PLD45EDA6F67827497





