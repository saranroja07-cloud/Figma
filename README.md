# Ex08 Event Registration Web Application
## Date: 03.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
~~~
template.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="page-introduction" ><img class="chess" src="img/chess1-1.png">
<div class="text-wrapper" >CHEST TOURNAMENT</div>
<p class="COMPETITIVE-CONTEST"><span clss="span" >&nbsp;</span>>
<span class="text-wrapper-2" > COMPETITIVE CONTEST&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; FOR THE FUTURE&nbsp;&nbsp;GRAND-MASTERS</span></p>
<div class="div">ENTRY FEE</div>
<p class="p" >DATE : 07 - 11</p>
<div class="text-wrapper-3" >VENUE - LINES HALL</div>
<p class="EVENTS_CLASSIC"><span class="text-wrapper-4" >EVENTS<br/></span>
<span class="text-wrapper-5" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1.</span>
<span class="text-wrapper-6" >&nbsp;</span>
<span class="text-wrapper-7" >CLASSIC</span>
<span class="text-wrapper-5" > - </span>
<span class="text-wrapper-8" >60min<br/></span>
<span class="text-wrapper-5" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. </span>
<span class="text-wrapper-9" >RAPID</span>
<span class="text-wrapper-5" > - </span>
<span class="text-wrapper-8" >10min - 30min<br/></span>
<span class="text-wrapper-5" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. </span>
<span class="text-wrapper-10" >BLITZ</span>
<span class="text-wrapper-5" > - </span>
<span class="text-wrapper-8" >10 min<br/></span>
<span class="text-wrapper-5" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. </span>
<span class="text-wrapper-11" >BULLET</span>
<span class="span" > -&nbsp;&nbsp;</span>
<span class="text-wrapper-8" >3min</span></p>
<div class="GRAND-PRIZE" >GRAND PRIZE&nbsp;&nbsp;50000</div>
<p class="THE-TIME-IS-TICKING" >THE TIME IS TICKING!<br>hURRY ! </p></div>
</body>
</html>

template global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Alfa Slab One-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Alfa Slab One-Regular";
  src: local("Alfa Slab One-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Alkatra-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Alkatra-Regular";
  src: local("Alkatra-Regular");
}

  template style.css

  .label {
  width: 301px;
  height: 198px;
}

.label .EVENTS-CLASSIC {
  position: fixed;
  top: 328px;
  left: 97px;
  width: 301px;
  font-family: "Alfa Slab One-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.label .text-wrapper {
  color: #ffffff;
}

.label .span {
  color: #000000;
  font-size: 16px;
}

.label .text-wrapper-2 {
  color: #000000;
  font-size: 24px;
}

.label .text-wrapper-3 {
  color: #ee2b11;
  font-size: 24px;
}

.label .text-wrapper-4 {
  font-family: "Alkatra-Regular", Helvetica;
  color: #000000;
  font-size: 16px;
}

.label .text-wrapper-5 {
  color: #dce31d;
  font-size: 24px;
}

.label .text-wrapper-6 {
  color: #0782b3eb;
  font-size: 24px;
}

.label .text-wrapper-7 {
  color: #8d18cced;
  font-size: 24px;
}

members.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="box" ><div class="group" ></div></div>
</body>
</html>

members.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;

members style.css

.box {
  display: flex;
  align-items: flex-start;
  min-width: 504px;
}

.box .group {
  position: fixed;
  width: 504px;
  height: 504px;
  z-index: 1;
  background-image: url(./img/chess3-1.png);
  background-size: cover;
  background-position: 50% 50%;
}
}

output.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" class="chess" src="img/chess4-1.png"></div>
</body>
</html>

output globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-rest/2.0/reset.min.css")
* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}
html,
body {
    margin: 0px;
    min-height: 100%;
}
button:focus-visible {
    outline: 2-x solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}
a {
    text-decoration: none;
}

output styles.css

.image{
    width: 430px;
    height: 430px;
}
.image.chess {
    position: fixed;
    top: 0;
    left: 0;
    width: 430px;
    height: 430px;
    aspect-ratio: 1;
    object-fit: cover;
}

~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-10 215352.png>)
![alt text](<Screenshot 2026-12-10 215340.png>)
![alt text](<Screenshot 2026-12-10 215329.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
