## Logistics
* If you don't have assignment 6 in, or you're concerned about getting assignment 7 in tonight, talk to me/email me.
* You can **email me** for help or use **DT Study** and I strongly encourage you to review the [Coding Train](https://github.com/mimetaur/cclab-fall-2019/wiki/Module-02:-Week-02#p5js-review-the-coding-train) videos I linked to last week.
* If you're stuck on the API assignment, watch the videos below:

## Video tutorials on JSON and APIs
* [What is JSON? Part I](https://www.youtube.com/watch?v=_NFkzw6oFtQ)
* [What is JSON? Part II](https://www.youtube.com/watch?v=118sDpLOClw)
* [Loading JSON from a URL](https://www.youtube.com/watch?v=6mT3r8Qn1VY)

## Computational aesthetics: a review
```javascript
function setup() {
  createCanvas(600, 600);
  noLoop();
}

function draw() {

  // draw the sky
  noStroke();
  fill(0, 0, 255);
  rect(0, 0, 800, 600);

  // draw the grass
  fill(0, 255, 0);
  rect(0, 400, 800, 200);

  // draw the main part of the house
  fill(255, 255, 0);
  rect(200, 250, 200, 200);

  // draw the roof
  fill(255, 0, 0);
  triangle(150, 250, 300, 100, 450, 250);

}
```
Is this an example of computational aesthetics? **Why or why not?**

To reiterate, computational aesthetics mean we're working with the material of computation: work should be **generative**, **interactive**, **data driven**, **complex**, or **intelligent**.

Tools commonly used in computational work (aka "creative coding") include **repetition**, **transformation**, **chance (randomness or noise)**, and **proceduralism**.

We often use concepts derived from computer science like **abstraction**, **encapsulation**, and  **parameterization**.

We'll look at some of these today as we work together on live-coding some sketches.

## Live-coding (full-class collaboration)

We're using Sol LeWitt's Wall Drawing's (again) as [shown at Mass MoCA](https://massmoca.org/sol-lewitt/).

#### [Sol LeWitt — Wall Drawing #154](https://massmoca.org/event/walldrawing154/)

A black outlined square with a red horizontal line from the midpoint of the left side toward the middle of the right side.

![#154 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_154.jpg)

```javascript
// a naive solution to wall drawing #154
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(250);
  
  stroke(20);
  noFill();
  rect(50,50,300,300);
  stroke(200,0,0);
  line(50,200,250,200);
}
```

```javascript
// a better solution to #154
function setup() {
  createCanvas(600, 600);
}

function draw() {
  background(250);

  draw154(width/2, height/2, width * 0.8, height * 0.8);
  noLoop();
}

function draw154(x, y, w, h) {
  stroke(20);
  noFill();
  
  rectMode(CENTER);
  push();
  translate(x, y);
  rect(0, 0, w, h);
  pop();
  
  fill(0);
  push();
  translate(x - (w / 2), y);
  stroke(220, 0, 0);
  line(0, 0, w * 0.66, 0);
  pop();
}
```

#### [Sol LeWitt — Wall Drawing #160](https://massmoca.org/event/walldrawing160/)

A black outlined square with a red diagonal line centered on the axis between the upper left and lower right corners and another red diagonal line centered on the axis between the lower left and upper right corners.

![#160 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_160.jpg)

```javascript
// wall drawing #86
function setup() {
  createCanvas(600, 400);
}

function draw() {
  background(180);
  for (let i = 0; i < 100; i++) {
    let lineStartX = random(width);
    let lineStartY = random(height);
    applyMatrix();
    translate(lineStartX, lineStartY);
    angleMode(DEGREES); 
    rotate(random(360));
    line(0, 0, 0, 120);
    resetMatrix();
  }
  noLoop();
}
```

#### [Sol LeWitt — Wall Drawing #422](https://massmoca.org/event/walldrawing422/)

The room (or wall) is divided vertically into fifteen parts. All one-, two-, three-, and four-part combinations of four colors, using color ink washes.

![#422 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_422.jpg)

#### [Sol LeWitt — Wall Drawing #86](https://massmoca.org/event/walldrawing86/)

Ten thousand lines about 10 inches (25 cm) long, covering the wall evenly.

![#86 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_86.jpg)

## In-class individual assignment (if there's time)
Approach this the same way I did translating the above wall drawings into code.

**NOTE** If you want to *actually* do this with 20,000 lines, you'll probably want to work locally like we did last week with Visual Studio Code or a similar text editor. You may find that the p5.js online editor is not up to the job.

#### [Sol LeWitt — Wall Drawing #1180](https://massmoca.org/event/wall-drawing-1180/)

Within a four-meter (160”) circle, draw 10,000 black straight lines and 10,000 black not straight lines. All lines are randomly spaced and equally distributed.

![#1180 image](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week03/examples/wall_drawing_1180.jpg)

## Reading
Read chapter 4 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5518438).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 31st.**

1. Read Form + Code chapter 3. Write a ~100 word response in our [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5518438).

2. Choose three of [Sol LeWitt's wall drawings](https://massmoca.org/sol-lewitt/), and adapt them as computational sketches. How you approach the code to this assignment depends on how comfortable you are with p5.js.

If you've been struggling with p5, start with the naive approach, and just use the p5 drawing functions to get the job done, like `line()`, `rect()`, and `ellipse()`.

If you're feeling more comfortable, use some combination of **repetition**, **transformation**, **randomness**, or **parameterization** in each of your sketches. Use functions, arrays, objects, and for loops as needed to achieve your goals.
