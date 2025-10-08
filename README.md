# Burger-and-Pizza-Website
Joyce Bila Burger and Pizza Website Proposal
The purpose of this website is to create awreness within the business food industry 

A responsive website for a burger and pizza restaurant with menu filtering, contact form, and modern design.
- 
## Features

- Responsive design that works on all devices
- Menu filtering by category (Burgers, Pizzas, Sides)
- Interactive order buttons
- Contact form
- Smooth scrolling navigation
- Modern UI with animations

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- JavaScript (for interactive features)
- Font Awesome icons
- Index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Burger & Pizza Palace</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #e74c3c;
            --secondary: #f39c12;
            --dark: #2c3e50;
            --light: #ecf0f1;
            --success: #2ecc71;
        }

        body {
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(to right, var(--dark), var(--primary));
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }

        .logo i {
            margin-right: 10px;
            color: var(--secondary);
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 1.5rem;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: var(--secondary);
        }

        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), 
                        url('https://images.unsplash.com/photo-1571091718767-18b5b1457add?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1472&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 6rem 1rem;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }

        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
        }

        .btn:hover {
            background: var(--secondary);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .section-title {
            text-align: center;
            margin: 3rem 0 2rem;
            color: var(--dark);
            position: relative;
        }

        .section-title:after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: var(--primary);
            margin: 10px auto;
        }

        .menu {
            padding: 3rem 0;
        }

        .menu-categories {
            display: flex;
            justify-content: center;
            margin-bottom: 2rem;
        }

        .category-btn {
            background: white;
            border: 2px solid var(--dark);
            padding: 0.5rem 1.5rem;
            margin: 0 0.5rem;
            border-radius: 30px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }

        .category-btn.active, .category-btn:hover {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .menu-items {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }

        .menu-item:hover {
            transform: translateY(-10px);
        }

        .item-image {
            height: 200px;
            overflow: hidden;
        }

        .item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .menu-item:hover .item-image img {
            transform: scale(1.1);
        }

        .item-info {
            padding: 1.5rem;
        }

        .item-info h3 {
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .item-info p {
            color: #666;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }

        .item-price {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .price {
            font-weight: bold;
            color: var(--primary);
            font-size: 1.2rem;
        }

        .order-btn {
            background: var(--secondary);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .order-btn:hover {
            background: var(--primary);
        }

        .about {
            background: var(--light);
            padding: 4rem 0;
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 3rem;
        }

        .about-text {
            flex: 1;
        }

        .about-image {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .about-image img {
            width: 100%;
            height: auto;
            display: block;
        }

        .contact {
            padding: 4rem 0;
        }

        .contact-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .contact-info {
            background: var(--dark);
            color: white;
            padding: 2rem;
            border-radius: 10px;
        }

        .contact-info h3 {
            margin-bottom: 1.5rem;
            color: var(--secondary);
        }

        .contact-info p {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
        }

        .contact-info i {
            margin-right: 10px;
            color: var(--secondary);
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }

        .form-group textarea {
            height: 150px;
            resize: vertical;
        }

        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 2rem 0;
        }

        .social-links {
            margin: 1rem 0;
        }

        .social-links a {
            color: white;
            font-size: 1.5rem;
            margin: 0 0.5rem;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: var(--secondary);
        }

        .github-section {
            background: var(--light);
            padding: 2rem 0;
            text-align: center;
        }

        .github-btn {
            background: #333;
            color: white;
            display: inline-flex;
            align-items: center;
            padding: 0.8rem 1.5rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            margin-top: 1rem;
            transition: background 0.3s;
        }

        .github-btn:hover {
            background: #555;
        }

        .github-btn i {
            margin-right: 10px;
            font-size: 1.2rem;
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }

            nav ul {
                margin-top: 1rem;
                flex-wrap: wrap;
                justify-content: center;
            }

            nav ul li {
                margin: 0.5rem;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .about-content {
                flex-direction: column;
            }

            .menu-categories {
                flex-wrap: wrap;
            }

            .category-btn {
                margin-bottom: 0.5rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-utensils"></i>
                    Burger & Pizza Palace
                </div>
                <nav>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#menu">Menu</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <section class="hero" id="home">
        <div class="container">
            <h1>Delicious Burgers & Pizzas</h1>
            <p>Experience the taste of perfection with our handcrafted burgers and wood-fired pizzas made from the finest ingredients.</p>
            <a href="#menu" class="btn">View Menu</a>
        </div>
    </section>

    <section class="menu" id="menu">
        <div class="container">
            <h2 class="section-title">Our Menu</h2>
            <div class="menu-categories">
                <button class="category-btn active" data-category="all">All Items</button>
                <button class="category-btn" data-category="burgers">Burgers</button>
                <button class="category-btn" data-category="pizzas">Pizzas</button>
                <button class="category-btn" data-category="sides">Sides</button>
            </div>
            <div class="menu-items">
                <div class="menu-item" data-category="burgers">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1398&q=80" alt="Classic Cheeseburger">
                    </div>
                    <div class="item-info">
                        <h3>Classic Cheeseburger</h3>
                        <p>Juicy beef patty with melted cheese, fresh lettuce, tomato, and our special sauce.</p>
                        <div class="item-price">
                            <span class="price">$12.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
                <div class="menu-item" data-category="burgers">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1553979459-d2229ba7433b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1368&q=80" alt="BBQ Bacon Burger">
                    </div>
                    <div class="item-info">
                        <h3>BBQ Bacon Burger</h3>
                        <p>Grilled beef patty with crispy bacon, onion rings, and smoky BBQ sauce.</p>
                        <div class="item-price">
                            <span class="price">$14.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
                <div class="menu-item" data-category="pizzas">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1380&q=80" alt="Margherita Pizza">
                    </div>
                    <div class="item-info">
                        <h3>Margherita Pizza</h3>
                        <p>Classic pizza with tomato sauce, fresh mozzarella, and basil leaves.</p>
                        <div class="item-price">
                            <span class="price">$16.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
                <div class="menu-item" data-category="pizzas">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1595708684082-a173bb3a06c5?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1374&q=80" alt="Pepperoni Pizza">
                    </div>
                    <div class="item-info">
                        <h3>Pepperoni Pizza</h3>
                        <p>Loaded with double pepperoni and extra cheese on a crispy crust.</p>
                        <div class="item-price">
                            <span class="price">$18.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
                <div class="menu-item" data-category="sides">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="French Fries">
                    </div>
                    <div class="item-info">
                        <h3>Crispy French Fries</h3>
                        <p>Golden brown fries seasoned with our special blend of spices.</p>
                        <div class="item-price">
                            <span class="price">$4.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
                <div class="menu-item" data-category="sides">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1526234362653-3b75a0c07438?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1374&q=80" alt="Onion Rings">
                    </div>
                    <div class="item-info">
                        <h3>Onion Rings</h3>
                        <p>Crispy battered onion rings served with dipping sauce.</p>
                        <div class="item-price">
                            <span class="price">$5.99</span>
                            <button class="order-btn">Order Now</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="about" id="about">
        <div class="container">
            <h2 class="section-title">About Us</h2>
            <div class="about-content">
                <div class="about-text">
                    <h3>Our Story</h3>
                    <p>Founded in 2010, Burger & Pizza Palace started as a small family-owned restaurant with a passion for creating the most delicious burgers and pizzas in town. Our secret recipes have been passed down through generations, ensuring every bite is packed with flavor.</p>
                    <p>We source only the freshest ingredients from local suppliers and prepare everything in-house daily. Our commitment to quality and customer satisfaction has made us a favorite destination for food lovers.</p>
                    <p>Whether you're craving a juicy burger or a wood-fired pizza, our skilled chefs craft each dish with care and attention to detail.</p>
                    <a href="#contact" class="btn">Visit Us</a>
                </div>
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Restaurant Interior">
                </div>
            </div>
        </div>
    </section>

    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title">Contact Us</h2>
            <div class="contact-content">
                <div class="contact-info">
                    <h3>Get In Touch</h3>
                    <p><i class="fas fa-map-marker-alt"></i> 123 Food Street, Tasty City, TC 12345</p>
                    <p><i class="fas fa-phone"></i> (555) 123-4567</p>
                    <p><i class="fas fa-envelope"></i> info@burgerpizzapalace.com</p>
                    <p><i class="fas fa-clock"></i> Mon-Sun: 11:00 AM - 10:00 PM</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
                <div class="contact-form">
                    <h3>Send Us a Message</h3>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Name</label>
                            <input type="text" id="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" required></textarea>
                        </div>
                        <button type="submit" class="btn">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <section class="github-section">
        <div class="container">
            <h2 class="section-title">GitHub Repository</h2>
            <p>This website is open source! You can find the complete code on GitHub.</p>
            <a href="https://github.com/yourusername/burger-pizza-website" class="github-btn" target="_blank">
                <i class="fab fa-github"></i> View on GitHub
            </a>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2023 Burger & Pizza Palace. All rights reserved.</p>
            <p>Made with <i class="fas fa-heart" style="color: var(--primary);"></i> for food lovers</p>
        </div>
    </footer>

    <script>
        // Menu category filtering
        document.addEventListener('DOMContentLoaded', function() {
            const categoryButtons = document.querySelectorAll('.category-btn');
            const menuItems = document.querySelectorAll('.menu-item');
            
            categoryButtons.forEach(button => {
                button.addEventListener('click', function() {
                    // Remove active class from all buttons
                    categoryButtons.forEach(btn => btn.classList.remove('active'));
                    
                    // Add active class to clicked button
                    this.classList.add('active');
                    
                    const category = this.getAttribute('data-category');
                    
                    // Show/hide menu items based on category
                    menuItems.forEach(item => {
                        if (category === 'all' || item.getAttribute('data-category') === category) {
                            item.style.display = 'block';
                        } else {
                            item.style.display = 'none';
                        }
                    });
                });
            });
            
            // Order button functionality
            const orderButtons = document.querySelectorAll('.order-btn');
            orderButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const itemName = this.closest('.item-info').querySelector('h3').textContent;
                    alert(`Added ${itemName} to your cart!`);
                });
            });
            
            // Smooth scrolling for navigation links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if(targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if(targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // Contact form submission
            const contactForm = document.getElementById('contactForm');
            if (contactForm) {
                contactForm.addEventListener('submit', function(e) {
                    e.preventDefault();
                    alert('Thank you for your message! We will get back to you soon.');
                    contactForm.reset();
                });
            }
        });
    </script>
</body>
</html>


## License

This project is open source and available under the [MIT License](LICENSE).
https://github.com/yj9623423-jpg/Burger-and-Pizza-Website.git
echo "# Burger-and-Pizza-Website" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/yj9623423-jpg/Burger-and-Pizza-Website.git
git push -u origin main
git remote add origin https://github.com/yj9623423-jpg/Burger-and-Pizza-Website.git
git branch -M main
git push -u origin main
