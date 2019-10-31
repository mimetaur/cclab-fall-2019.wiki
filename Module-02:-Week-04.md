## Parameterization
We've looked at parameterizing our sketches in the most basic way, by using global variables. But it can be slow to edit variables and reload a sketch.

GUIs can help speed up that feedback loop. Not every GUI is for users. Some are for designers to tweak their own work. Many installations contain some sort of "debug mode" where the variables of the sketch are exposed in a GUI. Sometimes the parameters are tweaked on another screen while they are running live.

Those of you using Unity are accustomed to exposing variables as GUI elements already, but that principle can be brought to any programming environment.

Let's try using a GUI library to speed up the process.

### An Example: Wall Drawing #86
![version 1](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week04/examples/images/drawing_086_01.png)
![version 2](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week04/examples/images/drawing_086_02.png)
![version 3](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week04/examples/images/drawing_086_03.png)

1. Download [this zip file](https://github.com/mimetaur/cclab-fall-2019/raw/master/module02/week04/examples/drawing_086.zip)
2. Open the `sketch.js` file in your editor
3. Open the `index.html` file in Chrome.

### Live Code: Convert Wall Drawing #1180 to code and add a GUI

Within a four-meter (160”) circle, draw 10,000 black straight lines and 10,000 black not straight lines. All lines are randomly spaced and equally distributed.

![#1180 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_1180.jpg)

1. Download [this zip file](https://github.com/mimetaur/cclab-fall-2019/raw/master/module02/week04/examples/drawing_01180.zip)
2. Open the `sketch.js` file in your editor
3. Open the `index.html` file in Chrome.

### On your own: convert Wall Drawing #154
Now that you have seen a few examples, try adding a GUI to Wall Drawing #154.

1. Download [this zip file](https://github.com/mimetaur/cclab-fall-2019/raw/master/module02/week04/examples/drawing_0154.zip)
2. Look at the code used in the previous examples. See if you can adapt it to your code.
3. It may also help to look at [the documentation](https://github.com/bitcraftlab/p5.gui)

## Resources
* [p5.gui](https://github.com/bitcraftlab/p5.gui)
* [p5 libraries](https://p5js.org/libraries/)

## Reading
Read chapter 5 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5522009).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 31st.**

1. Read Form + Code chapter 3. Write a ~100 word response in our [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5522009).

2. Try adding a GUI to two of your existing sketches. (If you can't figure it out, you can also try coding up some new sketches in the style of the Sol LeWitt Wall Drawings and use global variables instead.)

3. Pick your coolest sketch you've made so far in Module 2. It could be something you are particularly proud of visually, in the interaction, or in the code. There are no rules as to what this can be. Send it to me by the beginning of class next Thursday, and we'll do a "show and tell" in class where we look at both the output AND the code. Make sure you understand your code, don't just show something that you copy and pasted, because I'm going to ask you about how it works!