# Ex09 Event Registration Web Application
## Date:14-12-2026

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
```
iPhone 18 pro-1

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="text-wrapper" >SAVEETHA ENGINEERING</div>
<img class="images" src="img/images-1.png" />
<div class="rectangle" ></div>
<div class="div" >Login</div>
<div class="text-wrapper-2" >COLLEGE</div>
<div class="frame" ><div class="div-wrapper" ><div class="text-wrapper-3" >Register</div></div></div>
<div class="text-wrapper-4" >SPORTS DAY EVENT</div></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-MediumItalic", "weight": "500", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-MediumItalic";
  src: local("Inter-MediumItalic");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-BoldItalic";
  src: local("Inter-BoldItalic");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold Italic", "weight": "800", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold Italic";
  src: local("Inter-ExtraBold Italic");
}
/* @FONTWARNING[{"type": "restricted", "family": "K2D-Italic", "weight": "400", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "K2D-Italic";
  src: local("K2D-Italic");
}

style.css
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 51px;
  left: 4px;
  font-family: "Inter-MediumItalic", Helvetica;
  font-weight: 500;
  font-style: italic;
  color: #e71212;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .images {
  position: absolute;
  top: 177px;
  left: 87px;
  width: 212px;
  height: 212px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 530px;
  left: 113px;
  width: 159px;
  height: 56px;
  background-color: #bc1b1b;
}

.iphone-pro .div {
  position: absolute;
  top: 538px;
  left: 157px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 98px;
  left: 125px;
  font-family: "Inter-MediumItalic", Helvetica;
  font-weight: 500;
  font-style: italic;
  color: #ee0f0f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .frame {
  position: absolute;
  top: 647px;
  left: 101px;
  width: 199px;
  height: 59px;
  display: flex;
  background-color: #c01818;
}

.iphone-pro .div-wrapper {
  margin-top: 2px;
  width: 185px;
  height: 57px;
  display: flex;
  background-color: #c51313;
}

.iphone-pro .text-wrapper-3 {
  margin-top: 9px;
  width: 134px;
  height: 39px;
  margin-left: 26px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #190202;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 403px;
  left: 48px;
  font-family: "K2D-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #550676;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

iPhone 18 pro-2

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="text-wrapper" >SPORTS DAY EVENT</div>
<div class="div" >⚡Cricket</div>
<div class="text-wrapper-2" >⚡batminton</div>
<div class="text-wrapper-3" >⚡vollyball</div>
<div class="text-wrapper-4" >⚡100 mts</div>
<div class="text-wrapper-5" >⚡200 mts</div>
<div class="text-wrapper-6" >⚡400 mts</div>
<div class="text-wrapper-7" >⚡4*100 relay</div></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Kurale-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kurale-Regular";
  src: local("Kurale-Regular");
}


style.css

.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
}

.iphone-pro .text-wrapper {
  margin-left: 39px;
  width: 314px;
  height: 53px;
  margin-top: 39px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #200df3;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  margin-left: 83px;
  width: 129px;
  height: 47px;
  margin-top: 46px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-2 {
  margin-left: 83px;
  width: 177px;
  height: 47px;
  margin-top: 15px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  margin-left: 83px;
  width: 152px;
  height: 47px;
  margin-top: 17px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  margin-left: 84px;
  width: 151px;
  height: 47px;
  margin-top: 17px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-5 {
  margin-left: 84px;
  width: 157px;
  height: 47px;
  margin-top: 19px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-6 {
  margin-left: 83px;
  width: 157px;
  height: 47px;
  margin-top: 20px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-7 {
  margin-left: 84px;
  width: 210px;
  height: 47px;
  margin-top: 15px;
  font-family: "Kurale-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

iPhone 18 pro -3

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="text-wrapper" >Fill the details</div>
<div class="div" >EVENT REGISTRATION FORM</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-2" >Mobile Number</div>
<div class="rectangle-8" ></div>
<div class="rectangle-9" ></div>
<div class="rectangle-10" ></div>
<div class="text-wrapper-3" >Full Name</div>
<div class="text-wrapper-4" >Gender</div>
<div class="text-wrapper-5" >Age</div>
<div class="text-wrapper-6" >Register number</div>
<div class="text-wrapper-7" >Department</div>
<div class="text-wrapper-8" >Email ID</div>
<div class="text-wrapper-9" >Events to register</div>
<div class="text-wrapper-10" >Register</div></div>
</body>
</html>

global.css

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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css

.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 75px;
  left: 31px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .div {
  position: absolute;
  top: 34px;
  left: 31px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 166px;
  left: 64px;
  width: 4px;
  height: 2px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 115px;
  left: 57px;
  width: 290px;
  height: 37px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-3 {
  position: absolute;
  top: 250px;
  left: 57px;
  width: 192px;
  height: 36px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-4 {
  position: absolute;
  top: 184px;
  left: 57px;
  width: 237px;
  height: 34px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-5 {
  position: absolute;
  top: 316px;
  left: 58px;
  width: 326px;
  height: 47px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-6 {
  position: absolute;
  top: 384px;
  left: 57px;
  width: 266px;
  height: 42px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-7 {
  position: absolute;
  top: 453px;
  left: 57px;
  width: 313px;
  height: 49px;
  background-color: #d9d9d9;
  transform: rotate(-0.46deg);
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 460px;
  left: 64px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle-8 {
  position: absolute;
  top: 534px;
  left: 52px;
  width: 318px;
  height: 51px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-9 {
  position: absolute;
  top: 609px;
  left: 52px;
  width: 304px;
  height: 53px;
  background-color: #d9d9d9;
}

.iphone-pro .rectangle-10 {
  position: absolute;
  top: 748px;
  left: 98px;
  width: 211px;
  height: 60px;
  background-color: #be2222;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 122px;
  left: 68px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 189px;
  left: 73px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 260px;
  left: 73px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 325px;
  left: 66px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-7 {
  position: absolute;
  top: 386px;
  left: 68px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size:

iPhone 18 pro-4

index.html

<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="iphone-pro">
      <div class="text-wrapper">THANK YOU</div>
      <p class="we-are-all-eagerly">
        we are all eagerly waiting for your<br />
        participation in the sports event
      </p>
      <div class="div">Contact us</div>
      <div class="text-wrapper-2">E-mail</div>
      <div class="text-wrapper-3">saveethaengineering@gmail.com</div>
      <div class="text-wrapper-4">phone number</div>
      <div class="text-wrapper-5">6385198297</div>
    </div>
  </body>
</html>

global.css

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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css

.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
}

.iphone-pro .text-wrapper {
  margin-left: 79px;
  width: 217px;
  height: 44px;
  margin-top: 77px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #fd7b0a;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .we-are-all-eagerly {
  margin-left: 36px;
  width: 329px;
  height: 47px;
  margin-top: 42px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #0b023c;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  margin-left: 91px;
  width: 193px;
  height: 44px;
  margin-top: 183px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #c508ab;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-2 {
  margin-left: 149px;
  width: 75px;
  height: 29px;
  margin-top: 24px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  margin-left: 35px;
  width: 330px;
  height: 24px;
  margin-top: 16px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  margin-left: 116px;
  width: 143px;
  height: 24px;
  margin-top: 23px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  margin-left: 124px;
  width: 127px;
  height: 24px;
  margin-top: 16px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}


```

## OUTPUT:
<img width="1202" height="702" alt="image" src="https://github.com/user-attachments/assets/66c9c150-2a33-478b-9f2c-a3159eb3b599" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
