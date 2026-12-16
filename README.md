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
  <title>Smiley Drawing</title>
  <style>
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background-color: #add8e6;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    h2 {
      color: #212529;
      margin-bottom: 16px;
    }

    canvas {
      background-color: #ffffff;
      border: 2px solid #212529;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }
  </style>
</head>
<body>

  <h2>Smiley Face Using HTML5 Canvas</h2>
  <canvas id="myCanvas" width="400" height="300"></canvas>

  <script>
    const canvas = document.getElementById("myCanvas");
    const ctx = canvas.getContext("2d");

    function drawFace() {
      ctx.beginPath();
      ctx.arc(200, 150, 100, 0, Math.PI * 2);
      ctx.fillStyle = "#ffde00";
      ctx.fill();
      ctx.lineWidth = 3;
      ctx.strokeStyle = "#212529";
      ctx.stroke();
    }

    function drawEyes() {
      ctx.fillStyle = "#212529";

      // Left eye
      ctx.beginPath();
      ctx.arc(165, 120, 10, 0, Math.PI * 2);
      ctx.fill();

      // Right eye
      ctx.beginPath();
      ctx.arc(235, 120, 10, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawMouth() {
      ctx.beginPath();
      ctx.arc(200, 155, 50, 0, Math.PI);
      ctx.lineWidth = 5;
      ctx.lineCap = "round";
      ctx.strokeStyle = "#212529";
      ctx.stroke();
    }

    function drawSmiley() {
      drawFace();
      drawEyes();
      drawMouth();
    }

    drawSmiley();
  </script>

</body>
</html>



```


## OUTPUT
![alt text](image-1.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
