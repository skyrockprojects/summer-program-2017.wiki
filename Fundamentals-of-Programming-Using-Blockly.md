### What is Blockly
Blockly is a platform created by Google that allows users to create a program without actually typing out the entire thing. It's a great way to learn fundamentals of programming without getting bogged down by details like syntax or executing files.

---

### Creating our first program in Blockly
Let's write our first program using Blockly. [Click here](https://blockly-games.appspot.com/turtle?lang=en&level=1) to go to the page where you will be creating programs. On the left side of the screen, you should see a square with a round circle at its bottom left corner. That little square is actually a very obedient turtle. It will follow whatever instructions we give it. We want the turtle to walk along the edges of the square and return to the same location. 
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

### Improving upon our program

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

#### Fundamental element of programming: **loops**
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