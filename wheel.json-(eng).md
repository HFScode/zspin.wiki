The wheels' position is defined by a file called "wheel.json" placed in the database folder of the desired system.

It looks like this :

> wheel.json  


```xml

 {   "transitionTime": 170,   "selectPosition": 14,   "hide": false,  
 "hideStart": 1500,   "hideDuration": 1500,   "points": [
     {"x":-25, "y":80, "angle":-70, "scale":1, "index":1},
     {"x":-20, "y":80, "angle":-70, "scale":1, "index":2},
     {"x":-15, "y":80, "angle":-70, "scale":1, "index":3},
     {"x":-10, "y":80, "angle":-70, "scale":1, "index":4},
     {"x":-5, "y":80, "angle":-70, "scale":1, "index":5},
     {"x":0, "y":80, "angle":-70, "scale":1, "index":6},
     {"x":5, "y":80, "angle":-70, "scale":1, "index":7},
     {"x":10, "y":80, "angle":-70, "scale":1, "index":8},
     {"x":15, "y":80, "angle":-70, "scale":1, "index":9},
     {"x":20, "y":80, "angle":-70, "scale":1, "index":10},
     {"x":25, "y":80, "angle":-70, "scale":1, "index":11},
     {"x":30, "y":80, "angle":-70, "scale":1, "index":12},
     {"x":35, "y":80, "angle":-70, "scale":1, "index":13},
     {"x":40, "y":80, "angle":-70, "scale":1, "index":14},
     {"x":60, "y":80, "angle":0, "scale":2.2, "index":15},
     {"x":80, "y":80, "angle":-70, "scale":1, "index":14},
     {"x":85, "y":80, "angle":-70, "scale":1, "index":13},
     {"x":90, "y":80, "angle":-70, "scale":1, "index":12},
     {"x":95, "y":80, "angle":-70, "scale":1, "index":11},
     {"x":100, "y":80, "angle":-70, "scale":1, "index":10},
     {"x":105, "y":80, "angle":-70, "scale":1, "index":9},
     {"x":110, "y":80, "angle":-70, "scale":1, "index":8},
     {"x":115, "y":80, "angle":-70, "scale":1, "index":7}   ] }

```

You can validate your json file with [JSON Lint](http://jsonlint.com/).    

So you can act on :

 

 

 1. ***transitionTime***: The transition time for the passage of a wheel to another.
 2. ***selectPosition***: designates the active wheel, knowing that the numbering starts from 0. So in our example the wheel 14 is designated by the position of the index 15

 

 1. ***hide***: true / false, indicates if you want to activate the hide or not.

 

 1. ***hideStart***: designates from how long the hide will begin.
 2. ***hideDuration***: refers to the period that the wheels disappear.

 

 1. ***points***: Moves on your screen, the dots that make up your wheel.

 

 - *x*: location on the horizontal axis as a percentage.
 - *y*:  location on the vertical axis in percent.
 - *angle*: rotation of the element.
 - *scale*: zoom on the element.
 - *index*: numbering of the element. Warning selectPosition + 1

What gives in our example:

![](http://img15.hostingpics.net/pics/140712json.png)