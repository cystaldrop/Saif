<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Crystal Drop - Pure Water, Pure Life</title>
  <meta name="description" content="Crystal Drop - Advanced RO+UV+UF+Alkaline water purifiers for your family. 100% pure, safe & healthy drinking water."/>
  
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  
  <style>
    :root {
      --primary: #00b7eb;
      --primary-dark: #0099c7;
      --text: #1a1a1a;
      --light: #f8fcff;
      --gray: #6b7280;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', system-ui, sans-serif;
      color: var(--text);
      background: var(--light);
      line-height: 1.6;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Header & Nav */
    header {
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 1000;
      background: white;
      box-shadow: 0 2px 15px rgba(0,0,0,0.08);
      transition: background 0.3s;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 0;
    }

    .logo {
      font-size: 1.9rem;
      font-weight: 700;
      color: var(--primary-dark);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo::before {
      content: "💧";
      font-size: 2.1rem;
    }

    .nav-links {
      display: flex;
      gap: 38px;
      font-weight: 500;
    }

    .nav-links a {
      color: var(--text);
      text-decoration: none;
      transition: color 0.3s;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    .btn {
      padding: 10px 24px;
      border-radius: 50px;
      text-decoration: none;
      font-weight: 600;
      transition: all 0.3s;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-2px);
    }

    /* Hero */
    .hero {
      min-height: 100vh;
      background: linear-gradient(135deg, #e0f7ff 0%, #f0f9ff 100%);
      display: flex;
      align-items: center;
      padding-top: 80px;
    }

    .hero-content {
      max-width: 620px;
    }

    .hero h1 {
      font-size: 3.8rem;
      font-weight: 700;
      line-height: 1.15;
      margin-bottom: 1.4rem;
      color: #0f172a;
    }

    .hero h1 span {
      color: var(--primary);
    }

    .hero p {
      font-size: 1.28rem;
      color: var(--gray);
      margin-bottom: 2.5rem;
    }

    .hero-stats {
      display: flex;
      gap: 50px;
      margin-top: 2.5rem;
      font-size: 1.1rem;
    }

    .stat-number {
      color: var(--primary);
      font-weight: 700;
      font-size: 2.2rem;
      display: block;
    }

    /* Products */
    .products-section {
      padding: 120px 0 100px;
      background: white;
    }

    h2 {
      text-align: center;
      font-size: 3.2rem;
      margin-bottom: 1rem;
    }

    .section-subtitle {
      text-align: center;
      color: var(--gray);
      font-size: 1.2rem;
      margin-bottom: 60px;
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
      gap: 40px;
    }

    .product-card {
      background: white;
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 10px 40px rgba(0,183,235,0.12);
      transition: transform 0.4s, box-shadow 0.4s;
    }

    .product-card:hover {
      transform: translateY(-15px);
      box-shadow: 0 25px 60px rgba(0,183,235,0.2);
    }

    .product-img {
      height: 260px;
      background: #f0faff;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 30px;
    }

    .product-img img {
      max-height: 100%;
      max-width: 100%;
      object-fit: contain;
    }

    .product-info {
      padding: 28px;
    }

    .product-title {
      font-size: 1.6rem;
      margin-bottom: 12px;
    }

    .product-features {
      margin: 20px 0;
      color: var(--gray);
    }

    .product-features li {
      margin: 10px 0;
      padding-left: 24px;
      position: relative;
    }

    .product-features li::before {
      content: "✔";
      color: var(--primary);
      position: absolute;
      left: 0;
      font-weight: bold;
    }

    /* CTA */
    .cta-section {
      background: var(--primary);
      color: white;
      text-align: center;
      padding: 100px 20px;
    }

    .cta-section h2 {
      color: white;
    }

    /* Footer */
    footer {
      background: #0f172a;
      color: #94a3b8;
      padding: 80px 0 40px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 40px;
      margin-bottom: 60px;
    }

    @media (max-width: 900px) {
      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    @media (max-width: 600px) {
      .hero h1 { font-size: 2.8rem; }
      .nav-links { display: none; }
      .footer-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <header>
    <div class="container">
      <nav>
        <div class="logo">Crystal Drop</div>
        <div class="nav-links">
          <a href="#home">Home</a>
          <a href="#products">Products</a>
          <a href="#technology">Technology</a>
          <a href="#contact">Contact</a>
        </div>
        <a href="tel:+918000900800" class="btn btn-primary">Call Now</a>
      </nav>
    </div>
  </header>

  <section class="hero" id="home">
    <div class="container">
      <div class="hero-content">
        <h1>Pure Water,<br><span>Crystal Clear Life</span></h1>
        <p>Advanced 8-Stage RO+UV+UF+Alkaline+Copper+Taste Enhancer technology that gives you hospital-grade pure & healthy drinking water.</p>
        
        <div>
          <a href="tel:+918000900800" class="btn btn-primary" style="font-size:1.2rem; padding:14px 36px;">Get Yours Today</a>
        </div>

        <div class="hero-stats">
          <div>
            <span class="stat-number">8</span>
            Purification Stages
          </div>
          <div>
            <span class="stat-number">₹0</span>
            Maintenance for 1 Year*
          </div>
          <div>
            <span class="stat-number">96%</span>
            Customer Satisfaction
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="products-section" id="products">
    <div class="container">
      <h2>Our Smart Purifiers</h2>
      <p class="section-subtitle">Choose the perfect protection for your family</p>

      <div class="products-grid">
        <div class="product-card">
          <div class="product-img">
            <!-- Replace with real product image -->
            <img src="https://images.unsplash.com/photo-1615397349754-cfa2066a298e?w=600" alt="Crystal Drop Pro">
          </div>
          <div class="product-info">
            <h3 class="product-title">Crystal Drop Pro</h3>
            <div class="product-features">
              <li>8 Stage Advanced Purification</li>
              <li>RO + UV + UF + Alkaline</li>
              <li>Copper + Mineral Cartridge</li>
              <li>8L Storage</li>
              <li>Smart LED Display</li>
              <li>Digital Filter Life Indicator</li>
            </div>
            <div style="margin-top:20px; font-weight:600; color:var(--primary)">
              ₹18,990 <span style="color:#999; text-decoration:line-through; font-size:0.9rem">₹24,990</span>
            </div>
          </div>
        </div>

        <div class="product-card">
          <div class="product-img">
            <img src="https://images.unsplash.com/photo-1581092160560-1c1e428e9d65?w=600" alt="Crystal Drop Grand">
          </div>
          <div class="product-info">
            <h3 class="product-title">Crystal Drop Grand</h3>
            <div class="product-features">
              <li>10L Large Storage</li>
              <li>Wall + Table Top</li>
              <li>Hot & Normal Water Option</li>
              <li>UV LED in Tank</li>
              <li>Voice Assistance</li>
              <li>Best for large families</li>
            </div>
            <div style="margin-top:20px; font-weight:600; color:var(--primary)">
              ₹24,490 <span style="color:#999; text-decoration:line-through; font-size:0.9rem">₹32,990</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="cta-section">
    <div class="container">
      <h2>Want Crystal Clear Water Today?</h2>
      <p style="font-size:1.4rem; max-width:700px; margin:30px auto;">
        Free Installation • Free Water Test • 1 Year No Service Charge • 10 Days Replacement Guarantee
      </p>
      <a href="tel:+918000900800" class="btn" style="background:white; color:var(--primary); font-size:1.4rem; padding:18px 48px;">
        Call Now: 8000-900-800
      </a>
    </div>
  </section>

  <footer>
    <div class="container">
      <div class="footer-grid">
        <div>
          <div class="logo" style="color:white;">Crystal Drop</div>
          <p style="margin:20px 0;">Pure Water Solutions Since 2022<br>Trusted by 1,25,000+ Indian Families</p>
        </div>
        <div>
          <h4>Quick Links</h4>
          <ul style="list-style:none; margin-top:20px;">
            <li><a href="#" style="color:inherit; text-decoration:none;">Home</a></li>
            <li><a href="#" style="color:inherit; text-decoration:none;">Products</a></li>
            <li><a href="#" style="color:inherit; text-decoration:none;">Technology</a></li>
            <li><a href="#" style="color:inherit; text-decoration:none;">Warranty</a></li>
          </ul>
        </div>
        <div>
          <h4>Contact</h4>
          <ul style="list-style:none; margin-top:20px;">
            <li>1800-123-4567 (Toll Free)</li>
            <li>support@crystaldrop.in</li>
            <li>Mon-Sat: 9:00 AM - 8:00 PM</li>
          </ul>
        </div>
        <div>
          <h4>Service Areas</h4>
          <p style="margin-top:20px;">PAN India Service Network<br>500+ Cities • 2000+ Technicians</p>
        </div>
      </div>
      
      <div style="text-align:center; padding-top:30px; border-top:1px solid #334155;">
        <p>© 2026 Crystal Drop Water Technologies Pvt. Ltd. | All Rights Reserved</p>
      </div>
    </div>
  </footer>

</body>
</html>
