<MD.html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MD - 3D Prototype Parts</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f9f9f9;
      color: #333;
    }
    header {
      background: #222;
      color: white;
      padding: 15px;
      text-align: center;
    }
    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
    }
    .hero {
      text-align: center;
      padding: 50px 20px;
      background: #e6e6e6;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .product {
      background: white;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      text-align: center;
    }
    .about, .contact {
      padding: 40px 20px;
      text-align: center;
    }
    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 15px;
    }
    button {
      background: #222;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #444;
    }
  </style>
</head>
<body>

  <header>
    <h1>MD</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#products">Products</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <h2>High-Precision 3D Prototype Parts</h2>
    <p>We design and deliver quality 3D prototype parts for your projects.</p>
    <button>Shop Now</button>
  </section>

  <section class="products" id="products">
    <div class="product">
      <img src="https://via.placeholder.com/200" alt="Part 1">
      <h3>3D Part 1</h3>
      <p>₹500</p>
      <button>Add to Cart</button>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/200" alt="Part 2">
      <h3>3D Part 2</h3>
      <p>₹800</p>
      <button>Add to Cart</button>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/200" alt="Part 3">
      <h3>3D Part 3</h3>
      <p>₹1200</p>
      <button>Add to Cart</button>
    </div>
  </section>

  <section class="about" id="about">
    <h2>About MD</h2>
    <p>At MD, we specialize in designing and creating precise 3D prototype parts. With experience in mechanical design and assembly, we bring ideas into real-world solutions.</p>
  </section>

  <section class="contact" id="contact">
    <h2>Contact Us</h2>
    <p>Email: contact@md3dparts.com</p>
    <p>WhatsApp: +91 98765 43210</p>
    <form>
      <input type="text" placeholder="Your Name"><br><br>
      <input type="email" placeholder="Your Email"><br><br>
      <textarea placeholder="Your Message"></textarea><br><br>
      <button type="submit">Send</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 MD - 3D Prototype Parts</p>
  </footer>

</body>
</html>
