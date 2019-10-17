## Logistics
* **Grading - I'm behind!** Expect everything to be graded by Monday next week. If you missed an assignment or want to re-submit something along the way, now's your chance.
* I'm waiting to get a definitive list of CCLab section topics (what I have is still TBD)

## Topics
* Data art vs data visualization
* Example API: weather
* Exploring API's 1: endpoint reference docs
* Getting data with APIs using `loadJson()` and `preload()`
* Exploring API's 2: using `print()` and the JavaScript console in Chrome.
* `map()` aka massaging raw data to achieve aesthetic goals

## In-class exercise: using the openweather API to make a sketch

### Example 1
![Example 1 result](https://github.com/mimetaur/cclab-fall-2019/blob/master/module02/week02/examples/example01/example01.png)
```javascript
// Examples use OpenWeatherMap API:
// https://openweathermap.org/current
let weather;
function preload() {

  // get weather in New York
  // if you go to this URL, you should be able to see the data you can use
  // and if you install JSONView for Chrome it will be easier to understand
  let url = 'http://api.openweathermap.org/data/2.5/weather?q=New%20York&APPID=a8e27297355ca6f3d759a6a18fc680a3';
  weather = loadJSON(url);
}

function setup() {
  createCanvas(400, 400);
  noLoop();
}

function draw() {
  background(240);

  // if you open up the JavaScript console, you should see
  // something similar to clicking on the API url
  print(weather);

  // TODO
  // 1. make some variables to store data from the API
  // 2. remap some values to be more appropriate for pixels or colors
  // 3. write the actual drawing code
}
```


Take a look at the API and the API results, and try using it to draw something on the screen. I used the wind data. It's very simple, static data so don't worry about making ambitious results at this point. Use map to get results more appropriate for pixels and colors.


## Resources
* [JSONView Chrome Extension](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en)

## Reading
Read chapter 3 of Form + Code and post a short (~100 word) reading response to the [Canvas discussion thread](#).

All of the readings are available [here](https://github.com/mimetaur/cclab-fall-2019/tree/master/module02/readings).

## Homework
**All homework is due Thursday, October 24th.**

1. Read Form + Code chapter 3. Write a ~100 word response in our [Canvas discussion thread](#).

2. TBD
