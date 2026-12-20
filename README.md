# Ex07 Smiley Drawing using HTML5 Canvas
## Date:20/12/2026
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
<html>
<head>
    <title>Smiley Face</title>
    <style>
        body {
            text-align: center;
            background-color: black;
        }

        canvas {
            border: 3px solid darkgreen;
            background-color: yellow;
            margin-top: 15px;
        }
    </style>
</head>

<body>
    <canvas id="graph" width="800" height="500"></canvas>

    <script>
        canvas = document.getElementById("graph");
        ctx = canvas.getContext("2d");
        ctx.beginPath();
        ctx.arc(400, 240, 155, 0, 2 * Math.PI);
        ctx.fillStyle = "purple";
        ctx.strokeStyle = "black";
        ctx.lineWidth = 5;
        ctx.fill();
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(345, 195, 17, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(455, 195, 17, 0, 2 * Math.PI);
        ctx.fill();
        ctx.beginPath();
        ctx.arc(400, 245, 85, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 10;
        ctx.stroke();
        ctx.font = "bold 30px Arial";
        ctx.fillStyle = "darkgreen";
        ctx.fillText("ADRIEL DENNIS M -- [26012668]", 260, 455);
    </script>
</body>
</html>

```
## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
