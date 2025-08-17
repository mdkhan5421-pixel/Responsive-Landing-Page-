# Responsive-Landing-Page-
Author Md Akram Khan

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Responsive Landing Page</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      line-height: 1.6;
      color: #333;
    }

    header {
      background: #4f46e5;
      color: #fff;
      padding: 20px 50px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    header h1 {
      font-size: 24px;
    }

    nav ul {
      list-style: none;
      display: flex;
    }

    nav ul li {
      margin-left: 20px;
    }

    nav ul li a {
      text-decoration: none;
      color: #fff;
      font-weight: 500;
    }

    .hero {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 50px;
      flex-wrap: wrap;
      background: #f9fafb;
    }

    .hero-text {
      flex: 1;
      min-width: 300px;
    }

    .hero-text h2 {
      font-size: 2.5rem;
      margin-bottom: 20px;
      color: #111;
    }

    .hero-text p {
      margin-bottom: 20px;
      font-size: 1.1rem;
    }

    .hero-text button {
      padding: 12px 24px;
      background: #4f46e5;
      color: #fff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 1rem;
    }

    .hero-text button:hover {
      background: #4338ca;
    }

    .hero-image {
      flex: 1;
      min-width: 300px;
      text-align: center;
    }

    .hero-image img {
      max-width: 100%;
      border-radius: 12px;
    }

    footer {
      background: #111;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    /* Responsive */
    @media (max-width: 768px) {
      header {
        flex-direction: column;
        text-align: center;
      }

      nav ul {
        flex-direction: column;
        margin-top: 10px;
      }

      nav ul li {
        margin: 10px 0;
      }

      .hero {
        flex-direction: column;
        text-align: center;
      }

      .hero-text h2 {
        font-size: 2rem;
      }
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <h1>MyBrand</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Features</a></li>
        <li><a href="#">Pricing</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <div class="hero-text">
      <h2>Build Your Future With Us</h2>
      <p>Our platform helps you achieve success by providing the right tools and guidance. Start today and see the change tomorrow.</p>
      <button>Get Started</button>
    </div>
    <div class="hero-image">
      <img src="https://source.unsplash.com/600x400/?technology,business" alt="Landing Image">
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2025 MyBrand. All rights reserved.</p>
  </footer>
</body>
</html>
