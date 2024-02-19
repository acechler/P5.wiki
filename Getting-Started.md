# Getting Started

Template Code (Fixed Origin)

```js
function setup() {
    createCanvas(400, 400);
    rectMode(CENTER);
    angleMode(DEGREES);
}
  
function draw() {
    background(0);
    translate(width/2, height/2);
    rotate(50);
    rect(width/2, height/2, 100, 50);
}
  
```