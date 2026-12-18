# Ex08 Event Registration Web Application
## Date:18-12-1016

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

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="text-wrapper" >SAVEETHA ENGINEERING COLLEGE</div>
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="text" ></div>
<div class="div" >REGISTER</div>
<img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >LOG IN</div></div>
</body>
</html>


.iphone-pro {
  background-image: url(./img/iphone-18-pro-1.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 107px;
  left: 54px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .rectangle {
  position: absolute;
  top: 576px;
  left: 143px;
  width: 116px;
  height: 32px;
}

.iphone-pro .text {
  position: absolute;
  top: 205px;
  left: 32px;
  width: 1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .div {
  position: absolute;
  top: 580px;
  left: 150px;
  width: 106px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .sec-logo {
  position: absolute;
  top: 9px;
  left: 0;
  width: 402px;
  height: 81px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone-pro .rectangle-2 {
  position: absolute;
  top: 536px;
  left: 148px;
  width: 100px;
  height: 28px;
  background-color: #ffe500;
  opacity: 0.9;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 539px;
  left: 162px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="text-on-path" src="img/image.svg" />
<img class="img" src="img/text-on-path.svg" />
<div class="text-wrapper" >SEC</div>
<div class="div" >SIMT</div>
<div class="text-wrapper-2" >SSL</div>
<div class="text-wrapper-3" >SSM</div>
<div class="text-wrapper-4" >SCN</div>
<div class="text-wrapper-5" >SCP</div></div>
</body>
</html>

.iphone-pro {
  background-image: url(./img/iphone-18-pro-2.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .text-on-path {
  position: absolute;
  top: 438px;
  left: 19px;
  width: 208px;
  height: 208px;
}

.iphone-pro .img {
  position: absolute;
  top: 490px;
  left: 159px;
  width: 19px;
  height: 83px;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 486px;
  left: 19px;
  width: 100px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro .div {
  position: absolute;
  top: 484px;
  left: 278px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 580px;
  left: 19px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 580px;
  left: 285px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 677px;
  left: 19px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #fdf1f1;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 677px;
  left: 285px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >FULL NAME</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >GENDER</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >AGE</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >REGISTERED NO</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-5" >DEPARTMENT</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-6" >MOBILE NO</div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-7" >EVENT TO REGISTER</div>
<div class="rectangle-8" ></div>
<div class="rectangle-9" ></div>
<div class="text-wrapper-8" >REGISTER</div></div>
</body>
</html>



.iphone-pro {
    background-image: url("./img/iphone-18-pro-3.png");
    background-size: cover;
    background-position: center;
    width: 100%;
    min-width: 402px;
    min-height: 874px;
    position: relative;
}

/* Heading */
.iphone-pro .rectangle {
    top: 34px;
    left: 14px;
    width: 372px;
    height: 42px;
    background-color: #ffe500;
    position: absolute;
    opacity: 0.8;
}

.iphone-pro .text-wrapper {
    position: absolute;
    top: 41px;
    left: 20px;
    width: 368px;
    font-family: "Inter-Black", Helvetica;
    font-weight: 900;
    color: #000;
    font-size: 25px;
    letter-spacing: 0;
    line-height: normal;
    white-space: nowrap;
}

/* Labels */
.iphone-pro .div,
.iphone-pro .text-wrapper-2,
.iphone-pro .text-wrapper-3,
.iphone-pro .text-wrapper-4,
.iphone-pro .text-wrapper-5,
.iphone-pro .text-wrapper-6,
.iphone-pro .text-wrapper-7 {
    position: absolute;
    font-family: "Inter-Bold", Helvetica;
    font-weight: 700;
    color: #fff;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

.iphone-pro .div {
    top: 106px;
    left: 19px;
    width: 138px;
}

.iphone-pro .text-wrapper-2 {
    top: 195px;
    left: 19px;
}

.iphone-pro .text-wrapper-3 {
    top: 286px;
    left: 19px;
    width: 51px;
}

.iphone-pro .text-wrapper-4 {
    top: 375px;
    left: 22px;
}

.iphone-pro .text-wrapper-5 {
    top: 464px;
    left: 22px;
}

.iphone-pro .text-wrapper-6 {
    top: 553px;
    left: 24px;
}

.iphone-pro .text-wrapper-7 {
    top: 645px;
    left: 22px;
}

/* Input field backgrounds */
.iphone-pro .rectangle-2,
.iphone-pro .rectangle-3,
.iphone-pro .rectangle-4,
.iphone-pro .rectangle-5,
.iphone-pro .rectangle-6,
.iphone-pro .rectangle-7,
.iphone-pro .rectangle-8 {
    width: 362px;
    height: 50px;
    background-color: #fff;
    position: absolute;
    opacity: 0.8;
}

.iphone-pro .rectangle-2 {
    top: 135px;
    left: 19px;
}

.iphone-pro .rectangle-3 {
    top: 222px;
    left: 19px;
}

.iphone-pro .rectangle-4 {
    top: 314px;
    left: 18px;
}

.iphone-pro .rectangle-5 {
    top: 402px;
    left: 18px;
}

.iphone-pro .rectangle-6 {
    top: 491px;
    left: 19px;
}

.iphone-pro .rectangle-7 {
    top: 580px;
    left: 18px;
}

.iphone-pro .rectangle-8 {
    top: 671px;
    left: 18px;
}

/* Submit button */
.iphone-pro .rectangle-9 {
    top: 771px;
    left: 112px;
    width: 164px;
    height: 42px;
    background-color: #ffe500;
    position: absolute;
    opacity: 0.8;
}

.iphone-pro .text-wrapper-8 {
    position: absolute;
    top: 777px;
    left: 134px;
    font-family: "Inter-Black", Helvetica;
    font-weight: 900;
    color: #000;
    font-size: 24px;
    letter-spacing: 0;
    line-height: normal;
}

```


## OUTPUT:
<img width="1917" height="981" alt="image" src="https://github.com/user-attachments/assets/77753ce2-125f-4264-92fb-bc5423c5c967" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
