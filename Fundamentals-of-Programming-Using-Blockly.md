![](https://kristinlee0.files.wordpress.com/2015/02/screen-shot-2015-02-25-at-5-58-51-pm.png)

---

### Table of contents:

[1. What is Blockly](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#1-what-is-blockly)

[2. Creating our first program in Blockly](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#2-creating-our-first-program-in-blockly)

[3. Improving upon our program](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#3-improving-upon-our-program)

[4. Using loops in a different way](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#4-using-loops-in-a-different-way)

[5. Conditionals](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#5-conditionals)

* [5.1 Conditionals: Advanced Problem](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#51-conditionals-advanced-problem)
* [5.2 Conditionals: Checking for more than one conditions](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#52-conditionals-checking-for-more-than-one-conditions)
* [5.3 Conditionals: else](https://github.com/skyrockprojects/summer-program-2017/wiki/Fundamentals-of-Programming-Using-Blockly#53-conditionals-else)


---

### 1. What is Blockly
Blockly is a platform created by Google that allows users to create a program without actually typing out the entire thing. It's a great way to learn fundamentals of programming without getting bogged down by details like syntax or executing files.

---

### 2. Creating our first program in Blockly
Let's write our first program using Blockly. [Click here](https://blockly-games.appspot.com/turtle?lang=en&level=1) to go to the page where you will be creating programs. 

**Note**: If the above link doesn't work, download Blockly Offline by clicking [here](https://github.com/google/blockly-games/raw/offline/generated/blockly-games-en.zip).

On the left side of the screen, you should see a square with a round circle at its bottom left corner. That little square is actually a very obedient turtle. It will follow whatever instructions we give it. We want the turtle to walk along the edges of the square and return to the same location. 
Note: Each side of square is 100 units long.

**Discussion**: What instructions will you give the turtle to traverse the edges and return to the same point?

Now click on the text 'Turtle' and see should see two 'blocks' which say: ```move forward by 1000``` and ```turn right by 90```. These are all the actions the turtle is allowed to do. 

Drag the block that says ```turn right by 90``` into the white area and click on the red button which says ```Run Program```. You should see the turtle turn right by 90 degrees. You can also turn the turtle left by any angle provided in the dropdown menu in the aforementioned block.

Now that you have learned to master how to turn the turtle, drag the block responsible for moving the turtle into the white area and play with it for a while. Once you feel comfortable turning and moving the turtle, let's create a strategy to move the turn along the square edges.

**Discussion**: Now that you know the turtle can only rotate and move forward, what instructions will you give the turtle to traverse the edges and return to the same point?

A possible solution we can come up with is:

```
1. Move 100 units
2. Turn right by 90 degrees
3. Move 100 units
4. Turn right by 90 degrees
5. Move 100 units
6. Turn right by 90 degrees
7. Move 100 units
```

You can create the above solution by dragging in seven block and arranging them in a fashion inline with the above instructions. Run the program and you should see the turtle traverse the edges of the square. 

**Congratulations! You just created your first program!**

---

### 3. Improving upon our program

#### Identifying the problem
The program we created in the last section works perfectly. If you wanted to move the turtle along a pentagon, we could use the following instructions:

```
1. Move 100 units
2. Turn right by 72 degrees
3. Move 100 units
4. Turn right by 72 degrees
5. Move 100 units
6. Turn right by 72 degrees
7. Move 100 units
8. Turn right by 72 degrees
9. Move 100 units
```

What if we wanted the turtle to move along the edges of a polygon with 100 edges? The length of instructions would get really long! 

**Discussion**: What do you think could be a possible solution?


> ### Fundamental element of programming: **loops**


As you might have guessed, we can condense the instructions to traverse the edges of square into three lines:

```
Repeat 4 times:
   * Move 100 units
   * Turn right by 90 degrees
```

Similarly, we can condense the instructions to traverse the edges of pentagon into three lines:

```
Repeat 5 times:
   * Move 100 units
   * Turn right by 72 degrees
```

By telling the computer to repeat the same piece of code n number of times, we can greatly reduced our code. We can even write a set of instructions to traverse the edges of a polygon with n sides:

```
Repeat n times:
   * Move 100 units
   * Turn right by (360/n) degrees
```

When you are repeating a piece of program n times, you are *looping over* the piece of code n times. Hence, using the feature of repeating something many times is also known as using *loops* in programming jargon. Now let's learn how to use a loop in Blockly. 

Click on the text that says 'Loops' that drag the block into the white area. From the dropdown menu in the block, choose 4. This is the number of times you want to repeat the blocks. Now, we want to put the blocks that we want to be repeated inside the loop. We want one block of 'move' and one block of 'turn' inside the loop. 

Click 'Run Program' once you have set the blocks in place and voila! the turtle moves along the square edges with just three blocks instead of seven.

You are ready to move on to create more complicated programs now.

---

### 4. Using loops in a different way

In the last section, while using loops you already knew the number of times you wanted to run the loop. For example, for making the turtle traverse the edges of a hexagon, you know in advance you want to run the loop six times. There might be situations where you have to use a loop without knowing the exact number of times to run the loop. For example, if you know your destination is to the north but you don't know how far is it, you will repeat the action of taking one step in the north direction **until** you reach your destination. You didn't know the exact number of times to repeat the loop at the time you started walking. In this scenario, your set of instructions looked somewhat like:

```
repeat until i reach destination:
   take a step in north direction
```

Let's see an example where you will create a program using this approach. Click [here](https://blockly-games.appspot.com/maze?lang=en&level=4&skin=0) to view the problem. You need to help the person to reach their destination. 

**Discussion**: You can actually count the number of steps needed to take in each direction to reach the destination. However, is this the best approach? What if the destination is quite far?

Here are the instructions you will follow:

```
Repeat until person reaches destination:
  * move forward
  * turn left
  * move forward
  * turn right
```

> Note that this set of blocks will work for any distance as long as the path follows the same pattern. Hence, we are exploiting the same pattern which is independent of distance to write better code. 

---

### 5. Conditionals

[Click here](https://blockly-games.appspot.com/maze?lang=en&level=6&skin=0) to view our next challenge. The nature of the problem remains the same: we need to help the person navigate through the maze to reach their destination by giving clear and concise instructions. 

**Discussion**: In this problem, note that we have to instruct the person to turn left only when there is a path to the left. What are some other situations where you need to take an action only under a certain condition?

In this problem, we see a new kind of block: ```if path to the left```. This block will come in handy to check for a condition and when that condition is satisfied, take an appropriate action. In this case, the condition is whether or not there is a path to the left. If there is a path to the left, we instruct the person to turn left. 

Using blocks like 'if' or doing something only under a certain condition is known as using **conditionals** in programming jargon. 

> Conditionals are another fundamental element of programming

Coming back to the problem, the set of instructions is pretty straight-forward:

```
Until person reaches destination:
  * if there is path ahead:
    * move forward
  * if there is path to the left:
    * turn left
```

Now let's get to a more complicated problem and learn how to use conditionals to solver harder problems.

#### 5.1 Conditionals: Advanced Problem
[Click here](https://blockly-games.appspot.com/maze?lang=en&level=7&skin=0) to work on the next problem.

**Discussion**: What conditions will you check for to turn the person in the correct direction? Note that you are allowed to use the if condition only twice. 

In the current problem, we can check if there is a path to the left or to the right. However, as you might have found out, to get to the destination in shortest time, the person has to take a right turn whenever possible. Hence we will only check for a right turn and not check for a left turn.

#### 5.2 Conditionals: Checking for more than one conditions
Sometimes checking for one condition is not enough. You are required to check for more than one conditions. [Click here](https://blockly-games.appspot.com/maze?lang=en&level=8&skin=0) to work on a problem which will require you to check for left turn as well as right turn.

What strategy will you follow to make the person reach their destination?

#### 5.3 Conditionals: else
[Click here](https://blockly-games.appspot.com/maze?lang=en&level=9&skin=0) to view an even more advanced problem. Do you notice an if block which also has a slot for 'else'? There will be scenarios where you want to take an action only if a certain condition is NOT met. For instance, in the current problem, you want to go straight whenever possible. You want to check for left or right turns ONLY when you can't go straight ahead. In such a scenario, you can use the 'else' block.

Let's work on a [challenging problem](https://blockly-games.appspot.com/maze?lang=en&level=10&skin=0) to apply what you have learnt so far. 