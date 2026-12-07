# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07-12-26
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
    <title>Smiley</title>
    <style>
        canvas{
            border: 3px solid black;
        }
    </style>
</head>
<body>  
    <canvas id="smile" height="600" width="600"></canvas>
    <script>
        var v= document.getElementById('smile');
        var ctr=v.getContext('2d');
        ctr.beginPath();
        ctr.arc(300,300,100,0,2*Math.PI);
        ctr.fillStyle="cyan";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(250,290,20,0,2*Math.PI);
        ctr.fillStyle="black";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(300,350,20,0,Math.PI);
        ctr.fillStyle="black";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(350,290,20,0,2*Math.PI);
        ctr.fillStyle="black";
        ctr.fill();
        ctr.font = "25px Arial";
        ctr.fillStyle = "black";
        ctr.fillText("Mahalakshmi S", 240, 480);
        ctr.fillText("26008631", 240, 520);
    </script>
</body>
</html>
```


## OUTPUT
"C:\Users\acer\OneDrive\Pictures\Screenshots\Screenshot (24).png"
## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
