# Ex.05 Complex Problem: Restaurant Website
## Date:30.11.2026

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
restaurant.html

<html>
<head>
    <title>Restaurant</title>

    <link rel="stylesheet" href="restaurant.css">
</head>

<body >

    <header>
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <div class="hotel">
        <h1>FURBBLES</h1>
        <h2>Every bite tells a story</h2>
        <p class="quote">"People who like to eat are the best people"</p>
        <p class="about">Good food,warm company,and a table waiting for you</p>
    <div class="images">
        <img src="kitchenview.jpg" alt="Restaurant kitchenview">
        <img src="exterior 1.jpg" alt="Restaurant exterior">
        </div>

    </div>

    
    <footer>
        &copy;Subiksha 26019133
    </footer>

</body>
</html>

restaurant.css

body {
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial, sans-serif;
    color: white;
}


header{
    background-color: beige;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right:0%;

    display: flex;
    justify-content: space-around;
}

header a {
    color: rgb(14, 14, 14);
    font-family: "Times New Roman";
    font-size: 20px;
    font-weight: bold;
}


.hotel {
    padding: 20px;
}


h1 {
    font-size: 80px;
    color: rgb(20, 20, 1);
    margin: 0;
    font-weight: bold;
}


h2 {
    font-size: 35px;
    margin-top: 0;
    margin-bottom: 25px;
}


.quote {
    text-align: center;
    font-size: 28px;
    font-style: italic;
    margin-top: 20px;
}


.about {
    text-align: center;
    font-size: 26px;
    margin: 32px;
}


.images {
    display: flex;
    justify-content: center;
    gap: 100px;
}

.images img {
    width: 50%;
    height: 300px;
    object-fit: cover;
}


footer {
    background-color: beige;
    color: #7009d0;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}

menu.html

<html>
    <head>
        <title>MENU</title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <header>
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>MENU</h1>
    <div class="Menu1">
        
        <div class="Menu"><img src="Momos.jpg" alt="Momos"><h3>Momos</h3><p>Rs. 100</p></div>
        <div class="Menu"><img src="loaded fries.jpg" alt=";Loaded fries"><h3>Loaded fries</h3><p>Rs. 250</p></div>
        <div class="Menu"><img src="waffles.jpeg" alt="Waffles"><h3>Waffles</h3><p>Rs. 150</p></div>
        <div class="Menu"><img src="burger.png" alt="Burger"><h3>Burger</h3><p>Rs. 350</p></div>
        <div class="Menu"><img src="fried chicken.jpg" alt="Fried Chicken"><h3>Fried Chicken</h3><p>Rs. 500</p></div>
        <div class="Menu"><img src="pizza.jpg" alt="Pocket Pizza"><h3>Pocket Pizza</h3><p>Rs. 110</p></div>
        <div class="Menu"><img src="pasta.jpg" alt="Pasta"><h3>Pasta</h3><p>Rs. 250</p></div>
        <div class="Menu"><img src="chocolate.png" alt="Chocolate shake"><h3>Chocolate shake</h3><p>Rs. 150</p></div>
    </div>
    <footer>
        &copy;Subiksha 26019133
    </footer>


    </body>
</html>

menu.css

body 
{
    margin: 0;
    background-image: url(Background.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header{
    background-color: beige;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right:0%;

    display: flex;
    justify-content: space-around;
}

header a {
    color: rgb(14, 14, 14);
    font-family: "Times New Roman";
    font-size: 20px;
    font-weight: bold;
}
h1{
    color: black;
    font-size: 80px;
}

.Menu1 {
  display: flex;
  flex-wrap: direction:row;
  gap: 26px;
  justify-content: center;
  margin: 32px auto 0;
  max-width: 1318px;
}
.Menu {
  background: rgba(197, 186, 192, 0.96);
  color: #1f1d24;
  width: 280px;
  padding: 10px 14px 16px;
  border: 2px solid rgb(225, 213, 225);
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 14px 26px rgba(0, 0, 0, 0.32);
  transition: transform 180ms ease, box-shadow 180ms ease;


}
.Menu img
{
    width:100%;
    height:150px;
}
footer {
    background-color: beige;
    color: #7009d0;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}

admin.html

<html>
    <head>
        <title>Contact</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
         <header>
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>ADMIN</h1>
    <div class="Admin">
        
        <br><br>
        
        <div class="Admin1"><img src="SUBI.jpeg" alt="SUBIKSHA"><h3>Subiksha</h3><p>CEO</p></div>
        <div class="Admin1"><img src="rashmika.jpg" alt="RASHMIKA"><h3>Rashmika</h3><p>Marketing Manager</p></div>
        <div class="Admin1"><img src="vijay1.jpg" alt="VIJAY"><h3>Vijay</h3><p>Operations Manager</p></div>
        <div class="Admin1"><img src="vd.jpg" alt="VIJAY DEVARAKONDA"><h3>Vijay Devarakonda</h3><p>HR Manager</p></div>
        <div class="Admin1"><img src="sam.jpg" alt="SAMANTHA"><h3>Samantha</h3><p>Executive Chef</p></div>
        <div class="Admin1"><img src="mamitha.jpg" alt="MAMITHA"><h3>Mamitha</h3><p>Customer Service Manager</p></div>
    </div>
   
    <footer>
        &copy;Subiksha 26019133
    </footer>


    </body>
</html>

admin.css

body 
{
    margin: 0;
    background-image: url(Background.jpg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header{
    background-color: beige;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right:0%;

    display: flex;
    justify-content: space-around;
}

header a {
    color: rgb(14, 14, 14);
    font-family: "Times New Roman";
    font-size: 20px;
    font-weight: bold;
}
h1{
    color: black;
    font-size: 80px;
}

.Admin {
  display: flex;
  flex-wrap: direction:row;
  gap: 26px;
  justify-content: center;
  margin: 32px auto 0;
  max-width: 1318px;
}
.Admin1 {
  background: rgba(197, 186, 192, 0.96);
  color: #1f1d24;
  width: 280px;
  padding: 10px 14px 16px;
  border: 2px solid rgb(225, 213, 225);
  border-radius: 18px;
  text-align: center;
  box-shadow: 0 14px 26px rgba(0, 0, 0, 0.32);
  transition: transform 180ms ease, box-shadow 180ms ease;


}
.Admin1 img
{
    width:100%;
    height:170px;
}
footer {
    background-color: beige;
    color: #7009d0;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}

contact.html

<html>
    <head>
        <title>Contact</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
         <header>
        <a href="restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
       
      <div class="call">
         <h1>CONTACT</h1>
         <h3>Visit us at:</h3>
        <p>FURBBLES<br>KMC 9/4,Main Rd,Weavers Colony,<br> Nagercoil 629001<br>India</p>
        <h3>Phone:</h3>
        <p>+91 9486280476</p>
        <h3>Email ID:</h3>
        <p>furbble@gmail.com</p>
      </div>
      <footer>
        &copy;Subiksha 26019133
    </footer>
    </body>
</html>


contact.css

body
{
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial, sans-serif;
    color: white;
}
header{
    background-color: beige;
    padding: 20px;
    width: 40%;
    position: fixed;
    top:0%;
    right:0%;

    display: flex;
    justify-content: space-around;
}

header a {
    color: rgb(14, 14, 14);
    font-family: "Times New Roman";
    font-size: 20px;
    font-weight: bold;
}

.call 
{
  
  margin: auto;
  padding: 32px 25px;
  border-radius: 25px;
 
}
 .call h1 
{
  color: #110f10;
  font-family:'Times New Roman', Times, serif;
  font-size: 60px;
  margin: 20px 0 20px;
}
.call h3 
{
  color: #0fbcdf;
  font-size: 30px;
  margin: 15px 0 10px;
}
.call p 
{
  font-size: 25px;
  line-height: 2.00;
}
footer {
    background-color: beige;
    color: #7009d0;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}
```



## OUTPUT:

![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
