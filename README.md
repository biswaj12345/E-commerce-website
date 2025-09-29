<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ShopEase - Online Store</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background-color: #f8f8f8;
    }

    header {
      background-color: #2c3e50;
      color: white;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 32px;
    }

    .search-bar {
      display: flex;
      justify-content: center;
      padding: 15px;
      background-color: #ecf0f1;
    }

    .search-bar input {
      width: 80%;
      max-width: 500px;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 16px;
    }

    nav {
      background-color: #ffffff;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      padding: 10px 0;
      box-shadow: 0 2px 4px rgba(0,0,0,0.05);
    }

    nav a {
      margin: 8px 12px;
      text-decoration: none;
      color: #2c3e50;
      font-weight: 500;
    }

    nav a:hover {
      color: #e74c3c;
    }

    .product-section {
      max-width: 1200px;
      margin: 40px auto;
      padding: 0 20px;
    }

    .section-title {
      font-size: 24px;
      margin-bottom: 20px;
      border-bottom: 2px solid #e74c3c;
      display: inline-block;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 20px;
    }

    .product-card {
      background: #fff;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }

    .product-card:hover {
      transform: scale(1.02);
    }

    .product-card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }

    .product-info {
      padding: 15px;
    }

    .product-info h3 {
      margin: 0 0 8px;
      font-size: 18px;
    }

    .product-info p {
      margin: 0 0 10px;
      font-size: 14px;
      color: #555;
    }

    .product-price {
      font-weight: bold;
      color: #e74c3c;
      font-size: 16px;
    }

    footer {
      text-align: center;
      padding: 20px;
      background-color: #ecf0f1;
      color: #7f8c8d;
      font-size: 14px;
    }

    @media (max-width: 600px) {
      .search-bar input {
        width: 90%;
      }

      .product-info h3 {
        font-size: 16px;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>ShopEase</h1>
  </header>

  <!-- Search Bar -->
  <div class="search-bar">
    <input type="text" placeholder="Search for products...">
  </div>

  <!-- Navigation / Categories -->
  <nav>
    <a href="#">All</a>
    <a href="#">Clothing</a>
    <a href="#">Electronics</a>
    <a href="#">Home</a>
    <a href="#">Beauty</a>
    <a href="#">Sports</a>
  </nav>

  <!-- Product Section -->
  <div class="product-section">
    <div class="section-title">Featured Products</div>
    <div class="product-grid">

      <!-- Product Card -->
      <div class="product-card">
        <img src="https://via.placeholder.com/300x180" alt="Product 1">
        <div class="product-info">
          <h3>Wireless Headphones</h3>
          <p>Noise-cancelling, Bluetooth 5.0</p>
          <div class="product-price">$49.99</div>
        </div>
      </div>

      <!-- Product Card -->
      <div class="product-card">
        <img src="https://via.placeholder.com/300x180" alt="Product 2">
        <div class="product-info">
          <h3>Casual T-Shirt</h3>
          <p>Comfortable cotton fabric</p>
          <div class="product-price">$19.99</div>
        </div>
      </div>

      <!-- Product Card -->
      <div class="product-card">
        <img src="https://via.placeholder.com/300x180" alt="Product 3">
        <div class="product-info">
          <h3>Espresso Maker</h3>
          <p>Home brewing machine</p>
          <div class="product-price">$89.99</div>
        </div>
      </div>

      <!-- Product Card -->
      <div class="product-card">
        <img src="https://via.placeholder.com/300x180" alt="Product 4">
        <div class="product-info">
          <h3>Yoga Mat</h3>
          <p>Eco-friendly, non-slip</p>
          <div class="product-price">$25.00</div>
        </div>
      </div>

    </div>
  </div>

  <!-- Footer -->
  <footer>
    © 2025 ShopEase. All rights reserved.
  </footer>

</body>
</html>
