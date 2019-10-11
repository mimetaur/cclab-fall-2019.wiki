## Topics
* Week 6: Networked Ontologies and Computational Aesthetics
* [Slides Part 1 ](https://docs.google.com/presentation/d/1OL4TBW82xjvImFr3jQi9qMVVA2-21lLRiStTOd4UU7c/edit)
* Topic: p5.js versus Processing
* In-class exercise: making your first sketch in the p5.js editor

### p5.js vs Processing
* `size()` Processing is `createCanvas()` in p5
* `println()` in Processing is `print()` or `console.log()` in p5
* Instead of making variables with types like `int` or `bool` or `string` like in Processing, p5 uses `let` - e.g. `let myName = Nathan;`
* `void function myFunctionName()` becomes `function myFunctionName()`

## In-class exercise: a paintbrush app
1. Draw an ellipse with `ellipse()`
2. Change the fill color of the ellipse with `fill()`
3. Remove the outer stroke with `noStroke()`
4. Make variables (using `let`) for the **color** of the ellipse and the **radius** of the ellipse.
5. Now make the ellipse color be randomly chosen at startup (inside `setup()`) using `random()`
6. The ellipse needs to only draw to the screen if `mouseIsPressed`
6. Finally, make the ellipse change to a new random color when ANY KEY is pressed using another built in variable, `keyIsPressed`


## Resources
* [p5.js](https://p5js.org)
* [p5 editor](https://editor.p5js.org)
* [p5.js reference](https://p5js.org/reference/)


## Reading
Read chapter 2 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5499437).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 17th.**

1. Read Form + Code chapter 2. Write a ~100 word response in our [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5499437).

2. [Make a GitHub account](https://github.com/join).

3. Create four new sketches using the p5.js editor. Each one should get pasted into a [GitHub Gist](https://gist.github.com) and the Canvas assignment should contain the links. Here are some ideas for your four sketches:
    1. Recreate one of Sol Lewitt's [Wall Drawings](https://massmoca.org/sol-lewitt/) in p5.js
    2. Use [oblique strategies](http://stoney.sb.org/eno/oblique.html) to transform your in-class exercise in a new direction.
    3. Try re-creating one of the pieces from [Programmed](https://www.whitney.org/exhibitions/programmed) at the Whitney.
    4. Experiment with an idea from your Form + Code Chapter 2 reading.