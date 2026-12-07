<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>ZEVORA BEAUTY</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            background-color: beige;
            font-family: Arial, sans-serif;
            margin: 0;
            text-align: center;
        }

        header {
            background-color: #f5ead7;
            padding: 35px 15px;
        }

        h1 {
            color: goldenrod;
            font-size: 42px;
            letter-spacing: 3px;
        }

        h2 {
            color: saddlebrown;
        }

        p {
            color: #76502d;
            font-size: 16px;
            line-height: 1.6;
        }

        nav {
            background-color: saddlebrown;
            padding: 16px;
            position: sticky;
            top: 0;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
            font-size: 15px;
        }

        nav a:hover {
            color: gold;
        }

        section {
            padding: 35px 15px;
        }

        .products {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .product {
            background-color: white;
            padding: 20px;
            width: 260px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #00000018;
        }

        .product img {
            width: 100%;
            height: 190px;
            object-fit: cover;
            border-radius: 8px;
        }

        .product h3 {
            color: saddlebrown;
        }

        .price {
            color: goldenrod;
            font-weight: bold;
        }

        button {
            background-color: saddlebrown;
            color: white;
            padding: 12px 22px;
            border: none;
            border-radius: 5px;
            font-size: 15px;
            cursor: pointer;
        }

        button:hover {
            background-color: goldenrod;
        }

        .order-form {
            background-color: white;
            max-width: 450px;
            margin: auto;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #00000018;
        }

        input, select {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #c8b69d;
            border-radius: 5px;
        }

        footer {
            background-color: saddlebrown;
            color: white;
            padding: 20px;
        }

        footer p {
            color: white;
        }

        @media (max-width: 600px) {
            h1 {
                font-size: 30px;
            }

            nav a {
                margin: 5px;
                font-size: 13px;
            }

            .product {
                width: 100%;
                max-width: 320px;
            }
        }
    </style>
</head>

<body>

    <header id="home">
        <h1>ZEVORA BEAUTY</h1>
        <p>Elegance in every touch.</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#products">Products</a>
        <a href="#order">Order</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="about">
        <h2>Welcome to ZEVORA BEAUTY</h2>

        <p>Discover beauty. Discover confidence.</p>

        <p>
            Welcome to ZEVORA BEAUTY, where beauty meets confidence.
            Discover beautiful jewellery, perfumes and hair products.
        </p>
    </section>

    <section id="products">
        <h2>Our Products</h2>

        <div class="products">

            <div class="product">
                <img src="images/j.jpg"width=100,height=100 alt="Jewellery">
                <h3>Jewellery</h3>
                <p>Elegant accessories for every occasion.</p>
                <p class="price">KSh 500</p>
                <button onclick="chooseProduct('Jewellery')">
                    Order Now
                </button>
            </div>

            <div class="product">
                <img src="p.jpg" alt="Perfume">
                <h3>Perfumes</h3>
                <p>Beautiful fragrances for every occasion.</p>
                <p class="price">KSh 1,500</p>
                <button onclick="chooseProduct('Perfumes')">
                    Order Now
                </button>
            </div>

            <div class="product">
                <img src="hair.jpg" alt="Hair Products">
                <h3>Hair Products</h3>
                <p>Products to complete your beauty collection.</p>
                <p class="price">KSh 800</p>
                <button onclick="chooseProduct('Hair Products')">
                    Order Now
                </button>
            </div>

        </div>
    </section>

    <section id="order">
        <h2>Place Your Order</h2>

        <div class="order-form">

            <form id="orderForm">

                <input
                    type="text"
                    id="customerName"
                    placeholder="Your full name"
                    required
                >

                <input
                    type="tel"
                    id="customerPhone"
                    placeholder="Your phone number"
                    required
                >

                <select id="product" required>
                    <option value="">Choose a product</option>
                    <option value="Jewellery">Jewellery - KSh 500</option>
                    <option value="Perfumes">Perfumes - KSh 1,500</option>
                    <option value="Hair Products">Hair Products - KSh 800</option>
                </select>

                <input
                    type="number"
                    id="quantity"
                    min="1"
                    value="1"
                    required
                >

                <button type="submit">Submit Order</button>

            </form>

            <p id="message"></p>

        </div>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>Have questions? Get in touch with ZEVORA BEAUTY.</p>
        <p>Email: zevorabeauty@gmail.com</p>
    </section>

    <footer>
        <p>&copy; 2026 ZEVORA BEAUTY. All rights reserved.</p>
    </footer>

    <script>
        function chooseProduct(productName) {
            document.getElementById("product").value = productName;
            document.getElementById("order").scrollIntoView({
                behavior: "smooth"
            });
        }

        document.getElementById("orderForm").addEventListener(
            "submit",
            function(event) {
                event.preventDefault();

                document.getElementById("message").textContent =
                    "Your order form is ready for the next setup step.";

            }
        );
    </script>

</body>
</html>
