# Ex.05 Restaurant Website
# Date:16/11/2026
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
index.html
```
<index class="html">
    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Pearl Bistro Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>The Pearl Bistro</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">"Savour the Art of Fine Dining."</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="banner">
        <div class="banner-content">
            <h2>30% Off This Weekend</h2>
            <p>Delicious food, great ambience and unforgettable taste!</p>
            <a href="menu.html" class="btn">Explore Menu</a>
        </div>
    </section>

    <main class="cards">
        <section class="card">
            <h2>Our New Menu</h2>
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591" alt="Restaurant food">
            <p>
                Explore our delicious collection of Indian and
                international dishes. Enjoy fresh food prepared
                with love and quality ingredients.
            </p>
            <a href="menu.html">See our new menu</a>
        </section>

        <section class="card">
            <h2>Book a Table</h2>
            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4" alt="Restaurant dining area">
            <p>
                Enjoy a wonderful dining experience with your
                family and friends. Visit Spice Garden and
                make your moments special.
            </p>
            <a href="contact.html">Book your table now</a>
        </section>

        <section class="card">
            <h2>Opening Hours</h2>
            <img src="https://images.unsplash.com/photo-1556911220-bff31c812dba" alt="Restaurant kitchen">
            <p>
                Monday - Friday: 11 AM - 10 PM<br>
                Saturday: 11 AM - 11 PM<br>
                Sunday: 12 PM - 9 PM
            </p>
            <a href="contact.html">Contact Us</a>
        </section>
    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Sriimadhu RM</strong></p>
        <p>© 2026 The Pearl Bistro Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
</index>
```
menu.html
```
<menu class="html">
    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Menu - The Pearl Bistro</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>The Pearl Bistro</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">"Savour the Art of Fine Dining."</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="menu-heading">
        <h2>Our Delicious Menu</h2>
        <p>Fresh Ingredients | Amazing Taste | Happy Moments</p>
    </section>

    <main class="food-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd" alt="Burger">
            <h3>Chicken Burger</h3>
            <p>Juicy chicken burger with fresh vegetables.</p>
            <h4>₹180</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002" alt="Pizza">
            <h3>Margherita Pizza</h3>
            <p>Delicious pizza topped with cheese.</p>
            <h4>₹250</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624" alt="Noodles">
            <h3>Veg Noodles</h3>
            <p>Fresh noodles with vegetables and spices.</p>
            <h4>₹150</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c" alt="Salad">
            <h3>Fresh Salad</h3>
            <p>Healthy salad with fresh ingredients.</p>
            <h4>₹120</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38" alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>Classic pizza loaded with cheese.</p>
            <h4>₹280</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1" alt="Grilled Food">
            <h3>Grilled Chicken</h3>
            <p>Perfectly grilled and seasoned chicken.</p>
            <h4>₹260</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae" alt="Pasta">
            <h3>White Sauce Pasta</h3>
            <p>Creamy pasta with delicious white sauce.</p>
            <h4>₹190</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551183053-bf91a1d81141" alt="Sandwich">
            <h3>Veg Sandwich</h3>
            <p>Toasted sandwich with fresh vegetables.</p>
            <h4>₹130</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587" alt="Cake">
            <h3>Chocolate Cake</h3>
            <p>Rich and delicious chocolate cake.</p>
            <h4>₹140</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307" alt="Dessert">
            <h3>Chocolate Donut</h3>
            <p>Soft donut with chocolate topping.</p>
            <h4>₹90</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93" alt="Coffee">
            <h3>Hot Coffee</h3>
            <p>Freshly brewed aromatic coffee.</p>
            <h4>₹80</h4>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Sriimadhu RM</strong></p>
        <p>© 2026 The Pearl Bistro Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
</menu>
```
administration.html
```
<administration class="html">
    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration - The Pearl Bistro</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>The Pearl Bistro</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">"Savour the Art of Fine Dining."</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="admin-heading">
        <h2>Our Administration Team</h2>
        <p>Meet the People Behind Our Success</p>
    </section>

    <main class="admin-container">

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a" alt="Restaurant Manager">
            <h3>Arun Kumar</h3>
            <p>General Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c" alt="Head Chef">
            <h3>Rahul Sharma</h3>
            <p>Head Chef</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956" alt="HR Manager">
            <h3>Priya Sharma</h3>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e" alt="Finance Manager">
            <h3>Vikram Raj</h3>
            <p>Finance Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df" alt="Marketing Manager">
            <h3>Meena Devi</h3>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d" alt="Operations Manager">
            <h3>Karthik Raj</h3>
            <p>Operations Manager</p>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Sriimadhu RM</strong></p>
        <p>© 2026 The Pearl Bistro Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
</administration>
```
contact.html
```
<contact class="html">
    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - The Pearl Bistro</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>The Pearl Bistro</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">"Savour the Art of Fine Dining."</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="contact-heading">
        <h2>Contact Us</h2>
        <p>We would love to hear from you!</p>
    </section>

    <main class="contact-container">

        <div class="contact-card">
            <h3>Our Address</h3>
            <p>Spice Garden Restaurant</p>
            <p>25 Anna Salai, Chennai</p>
            <p>Tamil Nadu - 600002</p>
        </div>

        <div class="contact-card">
            <h3>Phone Number</h3>
            <p>+91 84385 10930</p>
        </div>

        <div class="contact-card">
            <h3>Email Address</h3>
            <p>thepearlbistro@gmail.com</p>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Sriimadhu RM</strong></p>
        <p>© 2026 The Pearl Bistro Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
</contact>
```
style.css
```
<style class="css">
    /* GENERAL SETTINGS */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f1e8;
    color: #333;
}

/* HEADER */
.header {
    min-height: 62px;
    padding: 8px 7%;
    background-color: #fffaf0;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo-icon {
    color: #1875d1;
    font-size: 30px;
}

.logo h1 {
    color: #1875d1;
    font-size: 23px;
}

.logo p {
    font-size: 9px;
    letter-spacing: 4px;
}

.tagline {
    color: #1875d1;
    font-family: Georgia, serif;
    font-size: 15px;
    font-style: italic;
}

/* NAVIGATION BAR */
.navbar {
    min-height: 38px;
    padding: 9px 14px;
    background-color: #1875d1;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 42px;
}

.navbar a {
    color: white;
    font-size: 13px;
    font-weight: bold;
    text-decoration: none;
}

.navbar a:hover {
    color: #ffd28a;
}

/* HOME PAGE BANNER */
.banner {
    height: 225px;
    min-height: 0;
    padding: 25px 10%;
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
        url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
}

.banner-content {
    color: white;
}

.banner-content h2 {
    margin-bottom: 8px;
    font-size: 34px;
}

.banner-content p {
    margin-bottom: 14px;
    font-size: 14px;
}

.btn {
    display: inline-block;
    padding: 8px 17px;
    border-radius: 5px;
    background-color: #e9a23b;
    color: white;
    font-size: 12px;
    font-weight: bold;
    text-decoration: none;
}

.btn:hover {
    background-color: #d58a27;
}

/* HOME PAGE CARDS */
.cards {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
    padding: 18px 7%;
}

.card {
    padding: 12px;
    border-radius: 8px;
    background-color: #fffaf0;
    box-shadow: 0 3px 9px rgba(0, 0, 0, 0.12);
}

.card h2 {
    margin-bottom: 9px;
    color: #1875d1;
    font-size: 19px;
}

.card img {
    display: block;
    width: 100%;
    height: 105px;
    margin-bottom: 8px;
    border-radius: 6px;
    object-fit: cover;
}

.card p {
    margin-bottom: 9px;
    font-size: 12px;
    line-height: 1.4;
}

.card a {
    color: #1875d1;
    font-size: 12px;
    font-weight: bold;
    text-decoration: none;
}

.card a:hover {
    color: #d58a27;
}

/* FOOTER */
.footer {
    padding: 9px;
    background-color: #1875d1;
    color: white;
    font-size: 11px;
    line-height: 1.5;
    text-align: center;
}

/* MENU PAGE */
.menu-heading {
    padding: 20px 15px;
    text-align: center;
}

.menu-heading h2 {
    margin-bottom: 8px;
    color: #1875d1;
    font-size: 28px;
}

.menu-heading p {
    font-size: 14px;
}

.food-container {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 15px;
    padding: 10px 5% 25px;
}

.food-card {
    padding: 12px;
    border-radius: 10px;
    background-color: #fffaf0;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.12);
    text-align: center;
}

.food-card img {
    width: 100%;
    height: 110px;
    border-radius: 7px;
    object-fit: cover;
}

.food-card h3 {
    margin: 8px 0;
    color: #1875d1;
    font-size: 16px;
}

.food-card p {
    font-size: 12px;
    line-height: 1.4;
}

.food-card h4 {
    margin-top: 7px;
    color: #d58a27;
    font-size: 17px;
}

/* ADMINISTRATION PAGE */
.admin-heading {
    padding: 25px 20px 15px;
    text-align: center;
}

.admin-heading h2 {
    margin-bottom: 8px;
    color: #1875d1;
    font-size: 30px;
}

.admin-heading p {
    font-size: 15px;
}

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
    padding: 15px 8% 35px;
}

.admin-card {
    padding: 18px;
    border-radius: 10px;
    background-color: #fffaf0;
    box-shadow: 0 3px 9px rgba(0, 0, 0, 0.12);
    text-align: center;
}

.admin-card img {
    width: 120px;
    height: 120px;
    margin-bottom: 10px;
    border-radius: 50%;
    object-fit: cover;
}

.admin-card h3 {
    margin-bottom: 6px;
    color: #1875d1;
    font-size: 17px;
}

.admin-card p {
    color: #d58a27;
    font-size: 14px;
    font-weight: bold;
}

/* CONTACT PAGE */
.contact-heading {
    padding: 30px 20px 15px;
    text-align: center;
}

.contact-heading h2 {
    margin-bottom: 8px;
    color: #1875d1;
    font-size: 30px;
}

.contact-heading p {
    font-size: 15px;
}

.contact-container {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
    padding: 15px 8% 40px;
}

.contact-card {
    padding: 25px 18px;
    border-radius: 10px;
    background-color: #fffaf0;
    box-shadow: 0 3px 9px rgba(0, 0, 0, 0.12);
    text-align: center;
}

.contact-card h3 {
    margin-bottom: 12px;
    color: #1875d1;
    font-size: 20px;
}

.contact-card p {
    font-size: 14px;
    line-height: 1.7;
}

/* TABLET SIZES */
@media (max-width: 1000px) {
    .food-container {
        grid-template-columns: repeat(3, minmax(0, 1fr));
    }
}

@media (max-width: 768px) {
    .header {
        padding: 10px 5%;
    }

    .navbar {
        gap: 20px;
    }

    .cards {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .food-container {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .admin-container {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .contact-container {
        grid-template-columns: 1fr;
    }
}

/* MOBILE SIZES */
@media (max-width: 600px) {
    .header {
        flex-direction: column;
        gap: 5px;
    }

    .tagline {
        font-size: 13px;
    }

    .navbar {
        gap: 12px;
        flex-wrap: wrap;
    }

    .navbar a {
        font-size: 12px;
    }

    .banner {
        height: 200px;
        padding: 20px 7%;
    }

    .banner-content h2 {
        font-size: 27px;
    }

    .banner-content p {
        font-size: 12px;
    }

    .cards,
    .food-container,
    .admin-container {
        grid-template-columns: 1fr;
    }

    .card img {
        height: 150px;
    }

    .food-card img {
        height: 170px;
    }
}
```
# OUTPUT:
HOME page
![alt text](<Screenshot 2026-12-05 225921.png>)

MENU page
![alt text](<Screenshot 2026-12-05 230007.png>)
![alt text](<Screenshot 2026-12-05 230040.png>)

ADMINISTRATION page
![alt text](<Screenshot 2026-12-05 230112.png>)

CONTACT US page
![alt text](<Screenshot 2026-12-05 230140.png>)
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
