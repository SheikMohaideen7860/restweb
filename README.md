# Ex.05 Complex Problem: Restaurant Website
## Date:30/11/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
HOME.HTML:

<html>
<head>
  <title>Home</title>
  <link href="home.css" rel="stylesheet">
</head>
<body>
  <div class="menu-links">
    <a href="home.html">HOME</a>
    <a href="Menu.html">MENU</a>
    <a href="Admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1>SAKURA</h1>
  <h2>The taste of Japan!</h2>
  <h3 id="id1">"Where every bite feels like home in Japan."</h3>
  <p>A cozy Japanese restaurant that brings authentic sushi, hot ramen, and crispy tempura straight from traditional Japanese recipes.</p>
  <div class="photos">
    <img src="interior1.JPEG" alt="Restaurant inside">
    <img src="interior2.JPEG" alt="Restaurant garden">
  </div>
  <footer>
    <p>&copy;M Sheik Mohaideen(26018610)</p>
  </footer>
</body>
</html>

HOME.CSS:

body 
{
  margin: 0;
  background-image: url('japan.JPEG');
  background-size: cover;
  background-repeat: no-repeat;
}
.menu-links
{
  text-align: right;
  padding: 20px 100px;
  font-size: 30px;
}
.menu-links a
{
  margin-left: 30px;
  color: white;
}
h1
{
  font-size: 100px;
  color: paleturquoise;
  margin: 0 40px;
}
h2
{
  font-size: 40px;
  color: white;
  margin: 0 40px;
}
h3
{
  font-size: 28px;
  font-style: oblique;
  text-align: center;
  color: white;
}
p
{
  font-size: 24px;
  text-align: center;
  color: white;
}
.photos
{
  display: flex;
  justify-content: center;
  gap: 80px;
  padding: 20px;
}
.photos img
{
  width: 500px;
  height: 280px;
  object-fit: cover;
}
footer
{
  background: black;
  color: white;
  text-align: center;
  right: 0;
  left: 0;
  bottom: 0;
  position: absolute;
}

MENU.HTML:

<html>
<head>
  <title>Menu-Sakura</title>
  <link href="menu.css" rel="stylesheet">
</head>
<body>
  <div class="menu-links">
    <a href="home.html">Home</a>
    <a href="Menu.html">Menu</a>
    <a href="Admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Menu</h1>
 <div class="dish-list">
    <div class="dish-box"><img src="sushi.jpeg" alt="Sushi"><h3>Sushi</h3><p>Rs. 300</p></div>
    <div class="dish-box"><img src="ramen.jpeg" alt="Ramen"><h3>Ramen</h3><p>Rs. 280</p></div>
    <div class="dish-box"><img src="tempura.jpeg" alt="Tempura"><h3>Tempura</h3><p>Rs. 240</p></div>
    <div class="dish-box"><img src="takoyaki.jpeg" alt="Takoyaki"><h3>Takoyaki</h3><p>Rs. 200</p></div>
    <div class="dish-box"><img src="gyoza.jpeg" alt="Gyoza"><h3>Gyoza</h3><p>Rs. 180</p></div>
    <div class="dish-box"><img src="okomiyaki.jpeg" alt="Okonomiyaki"><h3>Okonomiyaki</h3><p>Rs. 220</p></div>
    <div class="dish-box"><img src="mochi.jpeg" alt="Mochi"><h3>Mochi</h3><p>Rs. 120</p></div>
    <div class="dish-box"><img src="dorayaki.jpeg" alt="Dorayaki"><h3>Dorayaki</h3><p>Rs. 100</p></div>
  </div>
  <footer>
    <p>&copy;M Sheik Mohaideen(26018610)</p>
  </footer>
</body>
</html>

MENU.CSS:

body 
{
  margin: 0;
  background-image: url('japan.JPEG');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-links
{
  text-align: right;
  padding: 20px 100px;
  font-size: 30px;
}
h1 
{
  font-size: 100px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 1.5;
  color: white;
  margin: 0 40px;
}
.menu-links a
{
  margin-left: 30px;
  color: white;
}
.dish-list
{
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  padding: 20px;
}
.dish-box
{
  flex: 1 1 130px;
  background: ivory;
  border-radius: 12px;
  padding: 18px;
  text-align: center;
}
.dish-box img
{
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 10px;
}
.dish-box h3 
{
   margin: 15px 0 8px; font-size: 20px;
}
.dish-box p 
{
   margin: 0; font-weight: bold; 
}
footer
{
    background: black;
    color: white;
    bottom: 0;
    text-align: center;
    right: 0;
    left: 0;
    bottom: 0;
    position: absolute;
}

ADMIN.HTML:

<html>
<head>
  <title>Admin-Sakura</title>
  <link href="admin.css" rel="stylesheet">
</head>
<body>
  <div class="menu-links">
    <a href="home.html">Home</a>
    <a href="Menu.html">Menu</a>
    <a href="Admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Administration Team</h1>
  <div class="persons">
    <div class="p1">
      <img src="sheik.JPEG" alt="Hiroshi Tanaka">
      <h3>M Sheik Mohaideen</h3>
      <p>CEO</p>
    </div>
    <div class="p1">
      <img src="iron man.jpeg" alt="Yuki Sato">
      <h3>Iron Man</h3>
      <p>Marketing Manager</p>
    </div>
    <div class="p1">
      <img src="victor.jpeg" alt="Kenji Yamamoto">
      <h3>Victor Von Doom</h3>
      <p>Operations Manager</p>
    </div>
    <div class="p1">
      <img src="thor.jpeg" alt="Akira Suzuki">
      <h3>Thor</h3>
      <p>HR Manager</p>
    </div>
    <div class="p1">
      <img src="thanos.jpeg" alt="Takeshi Ito">
      <h3>Thanos</h3>
      <p>Executive Chef</p>
    </div>
    <div class="p1">
      <img src="spider man.jpeg" alt="Sakura Nakamura">
      <h3>Spider Man</h3>
      <p>Customer Service Manager</p>
    </div>
  </div>
  <footer>
    <p>&copy;M Sheik Mohaideen(26018610)</p>
  </footer>
</body>
</html>

ADMIN.CSS:

body 
{
  margin: 0;
  background-image: url('japan.JPEG');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-links 
{
  text-align: right;
  padding: 20px 100px;
  font-size: 30px;
}
.menu-links a 
{
  margin-left: 30px;
  color: white;
}
h1 
{
  font-size: 100px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 1.5;
  color: white;
  margin: 0 40px;
}
.persons 
{
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
  padding: 40px 20px;
}
.p1 
{
  flex: 1;
  min-width: 140px;
  background: rgba(255, 255, 255, 0.85);
  border-radius: 12px;
  padding: 12px;
  text-align: center;
}
.p1 img 
{
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 12px;
}
.p1 h3 
{
  margin: 10px 0 4px;
  color: mediumvioletred;
}
.p1 p
{
  margin: 0;
  font-size: 14px;
  color: black;
}
footer
{
    background: black;
    color: white;
    text-align: center;
    right: 0;
    left: 0;
    bottom: 0;
    position: absolute;
}

CONTACT.HTML:

<html>
<head>
  <title>Contact-Sakura</title>
  <link href="contact.css" rel="stylesheet">
</head>
<body>
  <div class="menu-links">
    <a href="home.html">Home</a>
    <a href="Menu.html">Menu</a>
    <a href="Admin.html">Admin</a>
    <a href="contact.html">Contact</a>
  </div>
  <h1>Contact</h1>
  <h2 id="de1">Visit us at:</h2>
  <h3 id="de2">
    24, Sakura-dori,<br>
    Shibuya,<br>
    Tokyo 150-0002,<br>
    Japan.
  </h3>
  <h2 id="de3">Phone:</h2>
  <h3 id="de4">+81 9023498745</h3>
  <h2 id="de5">Email ID:</h2>
  <h3 id="de6">sakura.restaurant@gmail.com</h3>
  <footer>
    <p>&copy;M Sheik Mohaideen(26018610)</p>
  </footer>
</body>
</html>

CONTACT.CSS:

body 
{
  margin: 0;
  background-image: url('japan.JPEG');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
}
.menu-links
{
  text-align: right;
  padding: 20px 100px;
  font-size: 40px;
}
.menu-links a
{
  margin-left: 30px;
  color: white;
}
h1
{
  font-size: 160px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: white;
  margin: 0 40px;
}
h2
{
  font-size: 60px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: red;
  margin: 0 40px;
}
h3
{
  font-size: 40px;
  font-weight: bold;
  font-style: oblique;
  text-align: left;
  line-height: 2;
  color: mistyrose;
  margin: 0 40px;
}
footer
{
    background: black;
    color: white;
    text-align: center;
    right: 0;
    left: 0;
    bottom: 0;
    position: absolute;
}
```

## OUTPUT:
## HOME:
![alt text](image.png)
## ADMIN:
![alt text](image-1.png)
## MENU:
![alt text](image-2.png)
## CONTACT:
![alt text](image-3.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
