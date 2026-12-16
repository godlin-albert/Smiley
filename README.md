# Ex07 Smiley Drawing using HTML5 Canvas
## Date:17/12/26
## reference no.:26012702

## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Canvas Smiley Face</title>
  <style>
    body {
      display: grid;
      place-items: center;
      min-height: 100vh;
      margin: 0;
      background-color: #f4fbf6;
      font-family: Arial, sans-serif;
    }

    canvas {
      width: min(80vw, 400px);
      height: auto;
    }
  </style>
</head>
<body>

  <canvas id="smiley" width="400" height="400" aria-label="A smiling yellow face">
    Your browser does not support the HTML5 canvas tag.
  </canvas>

  <script>
    const canvas = document.getElementById("smiley");
    const ctx = canvas.getContext("2d");

    const THEME = {
      faceFill: "#ffdf42",
      stroke: "#292929"
    };

    function drawFace(centerX, centerY) {
      ctx.beginPath();
      ctx.arc(centerX, centerY, 150, 0, Math.PI * 2);
      ctx.fillStyle = THEME.faceFill;
      ctx.fill();
      ctx.lineWidth = 6;
      ctx.strokeStyle = THEME.stroke;
      ctx.stroke();
    }

    function drawEyes(centerX, centerY) {
      ctx.fillStyle = THEME.stroke;
      ctx.beginPath();
      ctx.arc(centerX - 50, centerY - 40, 12, 0, Math.PI * 2);
      ctx.arc(centerX + 50, centerY - 40, 12, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawSmile(centerX, centerY) {
      ctx.beginPath();
      ctx.arc(centerX, centerY - 10, 75, 0.2, Math.PI - 0.2);
      ctx.lineWidth = 8;
      ctx.lineCap = "round";
      ctx.strokeStyle = THEME.stroke;
      ctx.stroke();
    }

    function renderSmiley() {
      if (!ctx) return;

      const centerX = canvas.width / 2;
      const centerY = canvas.height / 2;

      drawFace(centerX, centerY);
      drawEyes(centerX, centerY);
      drawSmile(centerX, centerY);
    }

    renderSmiley();
  </script>

</body>
</html>



```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
