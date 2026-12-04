# Ex.05 Restaurant Website
# Date:04.12.2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
index.html


<!DOCTYPE html>
<html>
<head>
    <title>Saffron & Stone</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <h1>SAFFRON & STONE</h1>
        <p>Authentic Taste, Memorable Moments</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="banner">
        <h2>30% OFF THIS WEEKEND</h2>
        <p>Enjoy delicious food prepared with fresh ingredients.
        Experience the perfect blend of taste and tradition.</p>
    </section>

    <section class="cards">

        <div class="card">
            <h2>Our New Menu</h2>
            <img src="images/food1.jpg" alt="Restaurant food">
            <p>Explore our delicious collection of traditional
            and modern dishes prepared by our expert chefs.</p>
            <a href="menu.html">See our new menu</a>
        </div>

        <div class="card">
            <h2>Book a Table</h2>
            <img src="images/food2.jpg" alt="Delicious food">
            <p>Enjoy a wonderful dining experience with your
            friends and family at Saffron & Stone.</p>
            <a href="contact.html">Contact us now</a>
        </div>

        <div class="card">
            <h2>Opening Hours</h2>
            <img src="images/chef.jpg" alt="Restaurant chef">
            <p>Visit us and enjoy freshly prepared meals.</p>
            <ul>
                <li>Mon - Fri: 10 AM - 10 PM</li>
                <li>Saturday: 10 AM - 11 PM</li>
                <li>Sunday: 10 AM - 9 PM</li>
            </ul>
        </div>

    </section>

    <footer>
        <p>Designed and Developed by Sharath</p>
    </footer>

</body>
</html>




menu.html


<!DOCTYPE html>
<html>
<head>
    <title>Our Menu - Saffron & Stone</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>SAFFRON & STONE</h1>
    <p>Authentic Taste, Memorable Moments</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<h2 class="menu-title">OUR SPECIAL MENU</h2>

<section class="menu-container">

    <div class="food">
        <img src="images/biryani.jpg">
        <h3>Chicken Biryani</h3>
        <p>Authentic aromatic rice with spices and chicken.</p>
        <h4>₹220</h4>
    </div>

    <div class="food">
        <img src="images/dosa.jpg">
        <h3>Masala Dosa</h3>
        <p>Crispy dosa served with chutney and sambar.</p>
        <h4>₹90</h4>
    </div>

    <div class="food">
        <img src="images/burger.jpg">
        <h3>Classic Burger</h3>
        <p>Fresh vegetables and delicious cheese filling.</p>
        <h4>₹150</h4>
    </div>

    <div class="food">
        <img src="images/pizza.jpg">
        <h3>Cheese Pizza</h3>
        <p>Delicious pizza topped with mozzarella cheese.</p>
        <h4>₹250</h4>
    </div>

    <div class="food">
        <img src="images/pasta.jpg">
        <h3>White Sauce Pasta</h3>
        <p>Creamy pasta prepared with fresh ingredients.</p>
        <h4>₹180</h4>
    </div>

    
    <div class="food">
        <img src="images/friedrice.jpg">
        <h3>Chicken Fried Rice</h3>
        <p>Delicious fried rice tossed with chicken and fresh vegetables.</p>
        <h4>₹170</h4>
    </div>


    <div class="food">
        <img src="images/paneer.jpg">
        <h3>Paneer Butter Masala</h3>
        <p>Soft paneer cooked in rich buttery gravy.</p>
        <h4>₹190</h4>
    </div>

    <div class="food">
        <img src="images/noodles.jpg">
        <h3>Hakka Noodles</h3>
        <p>Delicious noodles tossed with vegetables.</p>
        <h4>₹140</h4>
    </div>

    <div class="food">
        <img src="images/sandwich.jpg">
        <h3>Club Sandwich</h3>
        <p>Freshly prepared sandwich with tasty fillings.</p>
        <h4>₹120</h4>
    </div>

    <div class="food">
        <img src="images/idli.jpg">
        <h3>Idli Sambar</h3>
        <p>Soft steamed idlis served with hot sambar.</p>
        <h4>₹60</h4>
    </div>

    <div class="food">
        <img src="images/icecream.jpg">
        <h3>Vanilla Ice Cream</h3>
        <p>Refreshing and creamy vanilla ice cream.</p>
        <h4>₹80</h4>
    </div>

    <div class="food">
        <img src="images/brownie.jpg">
        <h3>Chocolate Brownie</h3>
        <p>Rich chocolate brownie with a soft centre.</p>
        <h4>₹110</h4>
    </div>

</section>

<footer>
    <p>Designed and Developed by Sharath</p>
</footer>

</body>
</html>


administration.html


<!DOCTYPE html>
<html>
<head>
    <title>Administration - Saffron & Stone</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>SAFFRON & STONE</h1>
    <p>Authentic Taste, Memorable Moments</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<h2 class="menu-title">MEET OUR TEAM</h2>

<section class="menu-container">

    <div class="food">
        <img src="images/manager.jpg" alt="Tony Stark">
        <h3>Tony Stark</h3>
        <p>Restaurant Manager</p>
    </div>

    <div class="food">
        <img src="images/headchef.jpg" alt="Gordon Ramsay">
        <h3>Gordon Ramsay</h3>
        <p>Head Chef</p>
    </div>

    <div class="food">
        <img src="images/assistantchef.jpg" alt="Peter Parker">
        <h3>Peter Parker</h3>
        <p>Assistant Chef</p>
    </div>

    <div class="food">
        <img src="images/hrmanager.jpg" alt="Black Widow">
        <h3>Black Widow</h3>
        <p>HR Manager</p>
    </div>

    <div class="food">
        <img src="images/financemanager.jpg" alt="Bruce Wayne">
        <h3>Bruce Wayne</h3>
        <p>Finance Manager</p>
    </div>

    <div class="food">
        <img src="images/relationsmanager.jpg" alt="Hermione Granger">
        <h3>Hermione Granger</h3>
        <p>Customer Relations Manager</p>
    </div>

</section>

<footer>
    <p>Designed and Developed by Sharath</p>
</footer>

</body>
</html>


contact.html


<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - Saffron & Stone</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>SAFFRON & STONE</h1>
    <p>Authentic Taste, Memorable Moments</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<h2 class="menu-title">CONTACT US</h2>

<section class="contact-container">

    <div class="contact-box">
        <h2>Visit Our Restaurant</h2>
        <p>12, Anna Nagar Main Road, Chennai, Tamil Nadu</p>
    </div>

    <div class="contact-box">
        <h2>Call Us</h2>
        <p>+91 88254 48339</p>
    </div>

    <div class="contact-box">
        <h2>Email Us</h2>
        <p>kcsharth@gmail.com</p>
    </div>

    <div class="contact-box">
        <h2>Opening Hours</h2>
        <p>Monday - Friday: 10 AM - 10 PM</p>
        <p>Saturday: 10 AM - 11 PM</p>
        <p>Sunday: 10 AM - 9 PM</p>
    </div>

</section>

<footer>
    <p>Designed and Developed by Sharath</p>
</footer>

</body>
</html>


style.css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fffaf0;
    color: #333333;
}

header {
    text-align: center;
    padding: 25px;
    background-color: #174936;
    color: white;
}

header h1 {
    font-size: 35px;
    letter-spacing: 3px;
}

header p {
    margin-top: 8px;
    color: #f4bd55;
}

nav {
    background-color: #d99032;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 20px;
    font-weight: bold;
}

nav a:hover {
    color: #174936;
}

.banner {
    background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)),
    url("images/food1.jpg");
    background-size: cover;
    background-position: center;
    text-align: center;
    padding: 90px 20px;
    color: white;
}

.banner h2 {
    font-size: 38px;
    margin-bottom: 15px;
    color: #ffc45c;
}

.banner p {
    font-size: 18px;
    line-height: 1.6;
}

.cards {
    display: flex;
    justify-content: space-around;
    gap: 25px;
    padding: 40px;
}

.card {
    background-color: white;
    width: 32%;
    padding: 20px;
    text-align: center;
    border: 1px solid #dddddd;
}

.card h2 {
    color: #174936;
    margin-bottom: 15px;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    margin-bottom: 15px;
}

.card p {
    line-height: 1.6;
    margin-bottom: 15px;
}

.card a {
    color: #b86b16;
    font-weight: bold;
    text-decoration: none;
}

.card ul {
    list-style: none;
    line-height: 2;
}

footer {
    background-color: #174936;
    color: white;
    text-align: center;
    padding: 20px;
}

@media (max-width: 768px) {
    .cards {
        flex-direction: column;
    }

    .card {
        width: 100%;
    }

    nav a {
        display: inline-block;
        margin: 8px;
    }
}



.menu-title {
    text-align: center;
    color: #174936;
    margin: 35px;
    font-size: 30px;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    padding: 30px 40px;
}

.food {
    background-color: white;
    text-align: center;
    padding: 15px;
    border: 1px solid #dddddd;
}

.food img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.food h3 {
    color: #174936;
    margin: 12px;
}

.food p {
    margin: 10px;
    line-height: 1.5;
}

.food h4 {
    color: #c47a20;
    font-size: 20px;
    margin: 10px;
}

@media (max-width: 768px) {
    .menu-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .menu-container {
        grid-template-columns: 1fr;
    }
}


/* Administration page images */

.menu-container .food img {
    height: 300px;
    object-fit: contain;
    object-position: center;
}


.contact-container {
    width: 80%;
    margin: 30px auto;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
}

.contact-box {
    background-color: white;
    padding: 35px;
    text-align: center;
    border: 1px solid #dddddd;
    border-radius: 8px;
}

.contact-box h2 {
    color: #174936;
    margin-bottom: 15px;
}

.contact-box p {
    line-height: 1.8;
    color: #444444;
}

@media (max-width: 600px) {
    .contact-container {
        grid-template-columns: 1fr;
    }
}


```



# OUTPUT:
![alt text](<Screenshot 2026-12-04 194542.png>)
![alt text](<Screenshot 2026-12-04 194557.png>)
![alt text](<Screenshot 2026-12-04 194611.png>)
![alt text](<Screenshot 2026-12-04 194625.png>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
