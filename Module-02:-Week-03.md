## Logistics
* If you don't have assignment 6 in, or you're concerned about getting assignment 7 in tonight, talk to me.
* You can **email me** for help or use **DT Study** and I strongly encourage you to review the [Coding Train](https://github.com/mimetaur/cclab-fall-2019/wiki/Module-02:-Week-02#p5js-review-the-coding-train) videos I linked to last week.

## Topics

### Computational aesthetics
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

Tools commonly used in computational work (aka "creative coding") include **repetition**, **randomness**, **noise**, and **proceduralism**.

We often use concepts derived from computer science like **abstraction**, **encapsulation**, and  **parameterization**.

We'll look at some of these today as we work together on live-coding some sketches.

### Live coding

#### [Sol LeWitt — Wall Drawing #154](https://massmoca.org/event/walldrawing154/)

A black outlined square with a red horizontal line from the midpoint of the left side toward the middle of the right side.

![#154 image](https://massmoca.org/wp-content/uploads/2015/12/detail-page-half-width-154-1280x1280.jpg)

#### [Sol LeWitt — Wall Drawing #160](https://massmoca.org/event/walldrawing160/)

A black outlined square with a red diagonal line centered on the axis between the upper left and lower right corners and another red diagonal line centered on the axis between the lower left and upper right corners.

![#160 image](https://massmoca.org/wp-content/uploads/2015/12/detail-page-half-width-160-1280x1280.jpg)




## Resources


## Reading
Read chapter 4 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](#).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 31st.**

1. Read Form + Code chapter 3. Write a ~100 word response in our [Canvas discussion thread](#).
