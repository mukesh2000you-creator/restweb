# Ex.07 Restaurant Website
## Date:2/12/26
## Reference no:26019585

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
Publish the website in the given URL.

## PROGRAM:
~~~

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice & Saffron - Restaurant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: #FAF3E0;
            color: #2B2B2B;
            line-height: 1.6;
        }

        /* Header */
        header {
            background-color: #5C162E;
            color: #FAF3E0;
            text-align: center;
            padding: 22px 10px;
        }

        header h1 {
            font-size: 2.5rem;
            letter-spacing: 2px;
            color: #E9C46A;
        }

        header p {
            font-size: 1rem;
            font-style: italic;
        }

        /* Navigation Bar */
        nav {
            background-color: #3D0E1E;
            text-align: center;
            padding: 12px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav ul {
            list-style: none;
        }

        nav ul li {
            display: inline-block;
            margin: 0 20px;
        }

        nav ul li a {
            color: #FAF3E0;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            padding: 6px 14px;
            border-radius: 4px;
            transition: background-color 0.3s;
        }

        nav ul li a:hover {
            background-color: #E9C46A;
            color: #3D0E1E;
        }

        /* Main Container */
        main {
            max-width: 1100px;
            margin: 30px auto;
            padding: 0 20px;
        }

        section {
            margin-bottom: 60px;
            scroll-margin-top: 70px;
        }

        /* Banner Section (Home) */
        .banner {
            background-image: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.pexels.com/photos/38579057/pexels-photo-38579057.jpeg?auto=compress&cs=tinysrgb&w=1200');
            background-size: cover;
            background-position: center;
            background-color: #5C162E;
            color: #FFFFFF;
            padding: 70px 40px;
            border-radius: 12px;
            margin-bottom: 30px;
        }

        .banner h2 {
            font-size: 2.4rem;
            color: #E9C46A;
            margin-bottom: 10px;
        }

        .banner p {
            max-width: 650px;
            font-size: 1.1rem;
        }

        /* 3-Column Cards (Home) */
        .cards-container {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            flex: 1;
            min-width: 280px;
            background-color: #FFFFFF;
            border: 1px solid #E0D4B8;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
        }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 15px;
        }

        .card h3 {
            color: #5C162E;
            margin-bottom: 10px;
        }

        .card a {
            display: inline-block;
            margin-top: 12px;
            color: #5C162E;
            font-weight: bold;
            text-decoration: underline;
        }

        /* Section Headings */
        .title-wrapper {
            text-align: center;
            margin-bottom: 25px;
        }

        .page-title {
            color: #5C162E;
            font-size: 2rem;
            border-bottom: 3px solid #E9C46A;
            display: inline-block;
            padding-bottom: 5px;
        }

        /* Grid for Menu (12 items) & Administration (6 people) */
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
        }

        .grid-item {
            background-color: #FFFFFF;
            border: 1px solid #E0D4B8;
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
        }

        .grid-item img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 12px;
        }

        .team-img {
            object-position: top;
        }

        .grid-item h3 {
            color: #5C162E;
            margin-bottom: 5px;
        }

        .price {
            color: #B5651D;
            font-weight: bold;
            font-size: 1.1rem;
            margin-top: 8px;
        }

        .designation {
            color: #666666;
            font-style: italic;
            font-weight: 600;
        }

        /* Contact Section */
        .contact-box {
            background-color: #FFFFFF;
            border: 1px solid #E0D4B8;
            border-radius: 10px;
            padding: 35px;
            max-width: 650px;
            margin: 0 auto;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
        }

        .contact-box p {
            font-size: 1.1rem;
            margin-bottom: 15px;
        }

        .contact-box strong {
            color: #5C162E;
        }

        /* Footer */
        footer {
            background-color: #5C162E;
            color: #FAF3E0;
            text-align: center;
            padding: 18px 10px;
            margin-top: 40px;
        }

        footer span {
            color: #E9C46A;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <header>
        <h1>SPICE & SAFFRON</h1>
        <p>Authentic Indian Fine Dining</p>
    </header>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#menu">Menu</a></li>
            <li><a href="#administration">Administration</a></li>
            <li><a href="#contact">Contact Us</a></li>
        </ul>
    </nav>

    <main>
        <!-- HOME SECTION -->
        <section id="home">
            <div class="banner">
                <h2>30% Off This Weekend</h2>
                <p>Experience traditional flavours crafted with fresh local spices. Join us for a royal feast with family and friends and enjoy special weekend discounts on all signature platters.</p>
            </div>

            <div class="cards-container">
                <article class="card">
                    <h3>Our New Menu</h3>
                    <img src="https://images.pexels.com/photos/8818732/pexels-photo-8818732.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Our New Menu">
                    <p>Explore our freshly curated menu featuring classic South and North Indian delicacies, tandoor specials, and handcrafted desserts.</p>
                    <a href="#menu">See our new menu</a>
                </article>

                <article class="card">
                    <h3>Book a Table</h3>
                    <img src="https://images.pexels.com/photos/40530206/pexels-photo-40530206.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Book a Table">
                    <p>Reserve your table in advance for family dinners, celebrations, or corporate lunches in our warm and welcoming dining hall.</p>
                    <a href="#contact">Book your table now</a>
                </article>

                <article class="card">
                    <h3>Opening Hours</h3>
                    <img src="https://images.pexels.com/photos/2544829/pexels-photo-2544829.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Opening Hours">
                    <p>We are open all week to serve you fresh, hot meals straight from our kitchen.</p>
                    <p><strong>Mon - Fri:</strong> 11:00 AM - 10:30 PM<br>
                       <strong>Sat - Sun:</strong> 10:00 AM - 11:30 PM</p>
                </article>
            </div>
        </section>

        <!-- MENU SECTION (12 FOOD ITEMS) -->
        <section id="menu">
            <div class="title-wrapper">
                <h2 class="page-title">Our Menu</h2>
            </div>

            <div class="grid-container">
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/12737817/pexels-photo-12737817.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Hyderabadi Chicken Biryani">
                    <h3>Hyderabadi Chicken Biryani</h3>
                    <p>Aromatic basmati rice slow-cooked with spiced chicken and saffron.</p>
                    <p class="price">₹280</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/30858402/pexels-photo-30858402.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Paneer Butter Masala">
                    <h3>Paneer Butter Masala</h3>
                    <p>Soft cottage cheese cubes simmered in rich tomato-butter gravy.</p>
                    <p class="price">₹240</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/38201890/pexels-photo-38201890.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Masala Dosa">
                    <h3>Masala Dosa</h3>
                    <p>Crispy golden crepe filled with spiced potato masala and chutneys.</p>
                    <p class="price">₹120</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/38163958/pexels-photo-38163958.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Butter Naan">
                    <h3>Butter Naan</h3>
                    <p>Soft clay-oven flatbread brushed generously with melted butter.</p>
                    <p class="price">₹60</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/38400478/pexels-photo-38400478.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Tandoori Chicken">
                    <h3>Tandoori Chicken</h3>
                    <p>Char-grilled chicken marinated overnight in yoghurt and spices.</p>
                    <p class="price">₹320</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/35532841/pexels-photo-35532841.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Chettinad Mutton Curry">
                    <h3>Chettinad Mutton Curry</h3>
                    <p>Tender mutton cooked with freshly ground black pepper and spices.</p>
                    <p class="price">₹360</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/5339079/pexels-photo-5339079.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Gobi Manchurian">
                    <h3>Gobi Manchurian</h3>
                    <p>Crispy cauliflower florets tossed in tangy Indo-Chinese sauce.</p>
                    <p class="price">₹180</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/28674561/pexels-photo-28674561.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Dal Makhani">
                    <h3>Dal Makhani</h3>
                    <p>Slow-simmered black lentils finished with cream and butter.</p>
                    <p class="price">₹210</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/8250276/pexels-photo-8250276.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Prawn Pepper Fry">
                    <h3>Prawn Pepper Fry</h3>
                    <p>Juicy prawns pan-roasted with curry leaves and crushed pepper.</p>
                    <p class="price">₹340</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/30392941/pexels-photo-30392941.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Veg Fried Rice">
                    <h3>Veg Fried Rice</h3>
                    <p>Wok-tossed basmati rice with crunchy seasonal vegetables.</p>
                    <p class="price">₹170</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/37294501/pexels-photo-37294501.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Gulab Jamun">
                    <h3>Gulab Jamun</h3>
                    <p>Warm milk-solid dumplings soaked in cardamom rose syrup.</p>
                    <p class="price">₹90</p>
                </div>
                <div class="grid-item">
                    <img src="https://images.pexels.com/photos/1469903/pexels-photo-1469903.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Madras Filter Coffee">
                    <h3>Madras Filter Coffee</h3>
                    <p>Traditional frothy decoction coffee brewed fresh in brass.</p>
                    <p class="price">₹50</p>
                </div>
            </div>
        </section>

        <!-- ADMINISTRATION SECTION (6 PEOPLE) -->
        <section id="administration">
            <div class="title-wrapper">
                <h2 class="page-title">Our Administration Team</h2>
            </div>

            <div class="grid-container">
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/30975982/pexels-photo-30975982.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Arjun Nair">
                    <h3>Arjun Nair</h3>
                    <p class="designation">Founder & CEO</p>
                </div>
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/5463856/pexels-photo-5463856.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Meenakshi Sundaram">
                    <h3>Meenakshi Sundaram</h3>
                    <p class="designation">Executive Head Chef</p>
                </div>
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/36645466/pexels-photo-36645466.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Karthik Subramanian">
                    <h3>Karthik Subramanian</h3>
                    <p class="designation">Operations Manager</p>
                </div>
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/29995646/pexels-photo-29995646.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Priya Darshini">
                    <h3>Priya Darshini</h3>
                    <p class="designation">Marketing & Events Head</p>
                </div>
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/39974547/pexels-photo-39974547.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Raghavendra Rao">
                    <h3>Raghavendra Rao</h3>
                    <p class="designation">Finance & Accounts Manager</p>
                </div>
                <div class="grid-item">
                    <img class="team-img" src="https://images.pexels.com/photos/34529440/pexels-photo-34529440.jpeg?auto=compress&cs=tinysrgb&w=600" alt="Divya Bharathi">
                    <h3>Divya Bharathi</h3>
                    <p class="designation">Customer Relations Lead</p>
                </div>
            </div>
        </section>

        <!-- CONTACT US SECTION -->
        <section id="contact">
            <div class="title-wrapper">
                <h2 class="page-title">Contact Us</h2>
            </div>

            <div class="contact-box">
                <p><strong>Address:</strong> No. 42, Anna Salai, Nungambakkam, Chennai, Tamil Nadu - 600034</p>
                <p><strong>Phone:</strong> +91 98401 23456 / 044-2825 6789</p>
                <p><strong>Email:</strong> reservations@spiceandsaffron.in</p>
                <p><strong>Working Hours:</strong> Mon - Fri (11:00 AM - 10:30 PM) | Sat - Sun (10:00 AM - 11:30 PM)</p>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Spice & Saffron Restaurant | Designed and Developed by <span>Mukesh Manohar</span></p>
    </footer>

</body>
</html>

~~~


## OUTPUT:

![alt text](<Screenshot 2026-12-02 163019.png>)
![alt text](<Screenshot 2026-12-02 163029.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
