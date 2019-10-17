## Logistics
* **Grading - I'm behind!** Expect everything to be graded by Monday next week. If you missed an assignment or want to re-submit something along the way, now's your chance.
* I'm waiting to get a definitive list of CCLab section topics (what I have is still TBD)

## Topics
* Data art vs data visualization
* Example API: [OpenWeatherAPI](https://openweathermap.org/api)
* Exploring API's 1: [endpoint reference docs](https://openweathermap.org/current)
* Getting data with APIs using `loadJSON()` and `preload()`
* Exploring API's 2: using `print()` and the JavaScript console in Chrome.
* `map()` aka massaging raw data to achieve aesthetic goals


## In-class exercise: using the openWeather API to make a sketch

**Note** Many API's won't work in the P5 editor due to security reasons. Expect to download the p5 complete package from [p5js.org](p5js.org) and use a code editor like Sublime, Visual Studio Code, or Brackets in order to work in p5 locally.

### Example 1
![Example 1 result](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week02/examples/example01/example01.png)
Check out the code [here](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week02/examples/example01/sketch.js)

**For your in-class exercise, make your own drawing using this data.** Take a look at the API and the API results, and try using it to draw something on the screen. I used the wind data. It's very simple, static data so don't worry about making ambitious results at this point. Use map to get results more appropriate for pixels and colors.

### Example 2
Check out the code [here](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week02/examples/example02/sketch.js) and run it locally. 

**For your in-class exercise**, make your own animation using pieces of API animation. You don't need to use my technique, in fact I encourage you not to!

## Resources
* [JSONView Chrome Extension](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en)
* [p5 reference: loadJSON](https://p5js.org/reference/#/p5/loadJSON)
* [p5 reference: map](https://p5js.org/reference/#/p5/map)

## Reading
Read chapter 3 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5509135).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 24th.**

1. Read Form + Code chapter 3. Write a ~100 word response in our [Canvas discussion thread](https://canvas.newschool.edu/courses/1460251/discussion_topics/5509135).

2. Make two sketches that use the OpenWeather API. One can be a flat image using `noLoop()` but one should be an animation. They should use data sources other than the ones in the example files. Create each one as a GitHub Gist, and send me the links.