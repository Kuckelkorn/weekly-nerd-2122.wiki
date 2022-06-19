# Generative Art

Art! Wherever you are art is always around you. From graffiti on the buildings to even the buildings in itself and ofcourse in the museums from the paintings on the wall and the statues. From the classical era to the renaissance to more abstract or modern art.
Even on the web there is art and that is what i'm going to write about. Generative art

## What is it?

Below is a quote from artjam about the origin and their meaning of generative art.

>The origin of generative art dates back to the 1960s and 1970s. This was the period when artists discovered the use of commercial computers in art. Over a period of time, artists began to use coding and algorithms to bring innovation to art.
>
> &mdash; *ArtJam [1]*

So generative art is the creation of art using code to make your piece. Whether it be with some amazing math equations or with the help of artificial intelligence with minimal intervention from the artist. A big advantage of generative art is the ease of making unique pieces of art very quickly by making only a few adjustments or the addition of 'randomness' to your code.

## Use of generative art

Besides making money on NFT's with your artwork there is no practical use for it. It is just really awesome your artworks can be dynamic and really engaging. To me the purpose of art is to make other people have a different view or experience and that should be the same with generative art, just because it is on the web doesn't mean it has to have a practical purpose.

## How to start making your own

### Using vanilla Javascript

And wit the help of SVG's you can very easily make your own.

For example by placing random circles in an svg. You can do it by using random values for the x,y position, the radius

```javascript
function drawCircles() {
  for (i = 0; i < 15; i++) {
    circle = document.createElementNS("http://www.w3.org/2000/svg", "circle");
    circle.setAttribute("r", Math.floor(Math.random() * 7) * 2 + 2) ;
    circle.setAttribute("cx", Math.floor(Math.random() * 4) * 20 + 20);
    circle.setAttribute("cy", Math.floor(Math.random() * 4) * 20 + 20);
    svg.appendChild(circle);
  }
}
drawCircles();
```

In this example code above, made by *Andy Fitzsimon [2]* He creates 15 circles with a random values. You can even rerun your code multiple times to see your artwork changing.

### Using P5.js

From their own site:
>p5.js is a JavaScript library for creative coding, with a focus on making coding accessible and inclusive for artists, designers, educators, beginners, and anyone else! p5.js is free and open-source because we believe software, and the tools to learn it, should be accessible to everyone.
>
> &mdash; *P5.js [3]*

P5 uses, just like processing, a setup and a canvas like this:

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  ellipse(50,50,80,80);
}
```

This function first makes a canvas of 400 by 400 pixels and then you set the background color with a greyscale in this case and you draw an ellipse with a height and width of 80px which makes a circle and the center is placed on the 50,50 as the x,y position.

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  if (mouseIsPressed) {
    fill(0);
  } else {
    fill(255);
  }
  ellipse(mouseX, mouseY, 80, 80);
}
```

In this code you create circles whenever you click on the canvas and then a circle will apear where you clicked. For further examples and more reading material check out their site [p5js.org](https://p5js.org/)

Ofcourse there are also a lot of other libraries that make it possible to make your own generative art. For example [Three JS](https://threejs.org/) which makes it easier to use 3D in general for your website but also if you want to explore with generative art.

## Sources

[1]: [What is Generative Art: Redefining Creativity](https://blog.artjam.com/generative-art)
[2]: [Generative art with vanilla JS](https://andyfitzsimon.com/posts/generative-design/)
[3]: [P5.js](https://p5js.org/)
