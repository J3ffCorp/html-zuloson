<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zuloson Transportation LLC</title>
  <meta name="description" content="Zuloson Transportation LLC - Reliable moving and transportation services for homes, apartments, offices, and deliveries." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #59606d;
      --primary-dark: #3f4550;
      --accent: #c9ccd3;
      --bg: #f4f6f8;
      --text: #1e232b;
      --muted: #647081;
      --white: #ffffff;
      --shadow: 0 14px 34px rgba(0, 0, 0, 0.10);
      --radius: 20px;
      --header-height: 84px;
      --section-space: clamp(4rem, 8vw, 6rem);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Poppins", sans-serif;
      color: var(--text);
      background: var(--bg);
      line-height: 1.6;
      overflow-x: hidden;
      position: relative;
    }

    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(244, 246, 248, 0.93), rgba(244, 246, 248, 0.95)),
        url("Zuloson logo.PNG");
      background-repeat: no-repeat;
      background-position: center;
      background-size: min(68vw, 680px);
      z-index: -2;
      pointer-events: none;
    }

    body::after {
      content: "";
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at top, rgba(89, 96, 109, 0.14), transparent 34%);
      z-index: -1;
      pointer-events: none;
    }

    img {
      display: block;
      max-width: 100%;
      height: auto;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    ul {
      list-style: none;
    }

    .container {
      width: min(1160px, calc(100% - 2rem));
      margin: 0 auto;
    }

    .section {
      padding: var(--section-space) 0;
      scroll-margin-top: calc(var(--header-height) + 18px);
    }

    .section-title {
      font-size: clamp(2rem, 4vw, 2.9rem);
      line-height: 1.12;
      text-align: center;
      margin-bottom: 0.8rem;
      color: var(--primary-dark);
    }

    .section-copy {
      max-width: 760px;
      margin: 0 auto 2.4rem;
      text-align: center;
      color: var(--muted);
    }

    .card {
      background: rgba(255, 255, 255, 0.9);
      border: 1px solid rgba(89, 96, 109, 0.08);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .site-header {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(89, 96, 109, 0.08);
    }

    .nav-wrap {
      min-height: var(--header-height);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.9rem;
      min-width: 0;
    }

    .brand-logo {
      width: 60px;
      height: 60px;
      object-fit: contain;
      border-radius: 50%;
      background: rgba(255,255,255,0.85);
      padding: 0.35rem;
      box-shadow: 0 8px 20px rgba(0,0,0,0.08);
      flex-shrink: 0;
    }

    .brand-text h1 {
      font-family: "Orbitron", sans-serif;
      font-size: 1rem;
      line-height: 1.15;
      color: var(--primary-dark);
    }

    .brand-text p {
      font-size: 0.83rem;
      color: var(--muted);
    }

    .nav-toggle {
      display: none;
      border: 0;
      background: transparent;
      font-size: 1.7rem;
      color: var(--primary-dark);
      cursor: pointer;
    }

    .nav-menu {
      display: flex;
      align-items: center;
      gap: 1.2rem;
      flex-wrap: wrap;
    }

    .nav-menu a {
      font-weight: 600;
      color: var(--text);
      transition: color 0.25s ease;
    }

    .nav-menu a:hover,
    .nav-menu a:focus-visible {
      color: var(--primary);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.95rem 1.35rem;
      border-radius: 999px;
      border: 0;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.25s ease, background 0.25s ease;
    }

    .btn:hover,
    .btn:focus-visible {
      transform: translateY(-2px);
      box-shadow: var(--shadow);
    }

    .btn-primary {
      background: var(--primary-dark);
      color: var(--white);
    }

    .btn-secondary {
      background: rgba(89, 96, 109, 0.10);
      color: var(--primary-dark);
    }

    .hero {
      padding: clamp(4.3rem, 9vw, 7.2rem) 0 clamp(3.5rem, 7vw, 5rem);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2rem;
      align-items: center;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      background: rgba(89, 96, 109, 0.12);
      color: var(--primary-dark);
      font-weight: 700;
      margin-bottom: 1rem;
    }

    .hero h2 {
      font-size: clamp(2.6rem, 5vw, 4.6rem);
      line-height: 1.02;
      margin-bottom: 1rem;
      color: var(--primary-dark);
    }

    .hero p {
      max-width: 650px;
      color: var(--muted);
      margin-bottom: 1.6rem;
      font-size: 1.05rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.9rem;
      margin-bottom: 1.5rem;
    }

    .quick-info {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1rem;
      margin-top: 1.1rem;
    }

    .info-box {
      padding: 1rem;
      background: rgba(255,255,255,0.88);
      border: 1px solid rgba(89, 96, 109, 0.08);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .info-box h3 {
      font-size: 1rem;
      margin-bottom: 0.35rem;
      color: var(--primary-dark);
    }

    .info-box p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .hero-card {
      padding: 1.25rem;
    }

    .hero-image {
      width: 100%;
      max-width: 460px;
      margin-inline: auto;
      aspect-ratio: 1 / 1;
      object-fit: contain;
      border-radius: calc(var(--radius) + 6px);
      background: linear-gradient(135deg, rgba(89,96,109,0.1), rgba(201,204,211,0.18));
      padding: 1.25rem;
    }

    .feature-grid,
    .service-grid,
    .why-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.25rem;
    }

    .feature-card,
    .service-card,
    .why-card,
    .contact-box,
    .quote-box {
      padding: 1.5rem;
    }

    .feature-card h3,
    .service-card h3,
    .why-card h3,
    .contact-box h3,
    .quote-box h3 {
      color: var(--primary-dark);
      margin-bottom: 0.55rem;
    }

    .feature-card p,
    .service-card p,
    .why-card p,
    .contact-box p,
    .quote-box p,
    .footer p {
      color: var(--muted);
    }

    .service-card strong {
      display: inline-block;
      margin-top: 0.8rem;
      color: var(--primary-dark);
    }

    .contact-wrap {
      display: grid;
      grid-template-columns: 0.95fr 1.05fr;
      gap: 1.4rem;
      align-items: start;
    }

    .contact-list {
      display: grid;
      gap: 0.8rem;
      margin-top: 1rem;
    }

    .contact-list li {
      color: var(--muted);
      word-break: break-word;
    }

    .quote-box form {
      display: grid;
      gap: 0.9rem;
      margin-top: 1rem;
    }

    .quote-box input,
    .quote-box textarea,
    .quote-box select {
      width: 100%;
      padding: 0.95rem 1rem;
      border: 1px solid rgba(89, 96, 109, 0.14);
      border-radius: 14px;
      font: inherit;
      background: rgba(255,255,255,0.96);
      color: var(--text);
    }

    .quote-box textarea {
      min-height: 120px;
      resize: vertical;
    }

    .footer {
      padding: 1.8rem 0 2.7rem;
      text-align: center;
      font-size: 0.95rem;
    }

    @media (max-width: 980px) {
      .hero-grid,
      .contact-wrap,
      .feature-grid,
      .service-grid,
      .why-grid {
        grid-template-columns: 1fr;
      }

      .quick-info {
        grid-template-columns: 1fr;
      }

      .hero-image {
        max-width: 420px;
      }
    }

    @media (max-width: 760px) {
      .nav-toggle {
        display: block;
      }

      .nav-menu {
        position: absolute;
        top: calc(100% + 0.4rem);
        right: 1rem;
        left: 1rem;
        background: rgba(255,255,255,0.98);
        border: 1px solid rgba(89, 96, 109, 0.08);
        border-radius: 16px;
        box-shadow: var(--shadow);
        padding: 1rem;
        display: none;
        flex-direction: column;
        align-items: stretch;
      }

      .nav-menu.open {
        display: flex;
      }

      .nav-menu a,
      .nav-menu .btn {
        width: 100%;
        text-align: center;
      }

      .hero h2 {
        max-width: 12ch;
      }

      .brand-text h1 {
        font-size: 0.9rem;
      }

      .brand-text p {
        font-size: 0.78rem;
      }
    }

    @media (max-width: 520px) {
      .container {
        width: min(100% - 1rem, 1160px);
      }

      .hero {
        padding-top: 2.7rem;
      }

      .feature-card,
      .service-card,
      .why-card,
      .contact-box,
      .quote-box,
      .hero-card {
        padding: 1.15rem;
      }

      body::before {
        background-size: min(95vw, 420px);
      }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container nav-wrap">
      <a href="#home" class="brand" aria-label="Zuloson Transportation LLC Home">
        <img class="brand-logo" src="Zuloson logo.PNG" alt="Zuloson Transportation LLC logo">
        <div class="brand-text">
          <h1>Zuloson Transportation LLC</h1>
          <p>Reliable Moving & Transportation Services</p>
        </div>
      </a>

      <button class="nav-toggle" aria-label="Toggle navigation" aria-expanded="false">☰</button>

      <nav class="nav-menu" id="navMenu">
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#why-us">Why Us</a>
        <a href="#quote">Quote</a>
        <a href="#contact">Contact</a>
        <a class="btn btn-primary" href="tel:+14050000000">Call Now</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">Fast • Careful • Dependable</span>
          <h2>Moving made simple with a team you can trust.</h2>
          <p>
            Zuloson Transportation LLC provides dependable moving and transportation services for homes,
            apartments, offices, furniture delivery, and local hauling. We help you move with care,
            speed, and professionalism.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#quote">Get a Free Quote</a>
            <a class="btn btn-secondary" href="#services">View Services</a>
          </div>

          <div class="quick-info">
            <div class="info-box">
              <h3>Service Area</h3>
              <p>Oklahoma City metro and surrounding areas</p>
            </div>
            <div class="info-box">
              <h3>Availability</h3>
              <p>Replace with your business hours</p>
            </div>
            <div class="info-box">
              <h3>Phone</h3>
              <p>Replace with your business number</p>
            </div>
          </div>
        </div>

        <div class="card hero-card">
          <img class="hero-image" src="Zuloson logo.PNG" alt="Zuloson Transportation LLC logo and brand image" />
        </div>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <h2 class="section-title">About Zuloson Transportation LLC</h2>
        <p class="section-copy">
          We help individuals, families, and businesses move with confidence. Whether you are relocating,
          delivering furniture, or handling a light commercial move, our goal is to give you a smooth,
          stress-free experience from pickup to delivery.
        </p>

        <div class="feature-grid">
          <article class="card feature-card">
            <h3>Professional Service</h3>
            <p>We show up ready to work, treat your property with respect, and communicate clearly every step of the way.</p>
          </article>
          <article class="card feature-card">
            <h3>Careful Handling</h3>
            <p>From furniture to boxes and appliances, we handle your items with care and move them safely.</p>
          </article>
          <article class="card feature-card">
            <h3>Dependable Scheduling</h3>
            <p>We value your time and work to keep your move organized, efficient, and on schedule.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="services">
      <div class="container">
        <h2 class="section-title">Our Services</h2>
        <p class="section-copy">
          Built for customers who need reliable transportation and moving support without the headache.
        </p>

        <div class="service-grid">
          <article class="card service-card">
            <h3>Residential Moves</h3>
            <p>Apartment, condo, and house moves handled with care and efficiency.</p>
            <strong>Great for local moves and home transitions.</strong>
          </article>
          <article class="card service-card">
            <h3>Furniture Delivery</h3>
            <p>Need a couch, bed, table, or appliance picked up and delivered? We have you covered.</p>
            <strong>Perfect for store pickups and private purchases.</strong>
          </article>
          <article class="card service-card">
            <h3>Office & Small Business Moves</h3>
            <p>Professional support for offices, equipment, boxes, and light commercial relocation needs.</p>
            <strong>Reliable for business transitions.</strong>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="why-us">
      <div class="container">
        <h2 class="section-title">Why Choose Us</h2>
        <p class="section-copy">
          We focus on the things that matter most: showing up, doing the job right, and making the move easier on you.
        </p>

        <div class="why-grid">
          <article class="card why-card">
            <h3>Responsive Communication</h3>
            <p>Questions, scheduling, and updates handled clearly so you always know what is happening.</p>
          </article>
          <article class="card why-card">
            <h3>Clean, Modern Experience</h3>
            <p>A professional brand and customer-first approach that gives people confidence from the first click.</p>
          </article>
          <article class="card why-card">
            <h3>Built for Trust</h3>
            <p>Our business is built on reliability, respect, and earning repeat customers through strong service.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="quote">
      <div class="container">
        <h2 class="section-title">Request a Free Quote</h2>
        <p class="section-copy">
          Use this section to collect customer details. For now it is a clean front-end form and can be connected later.
        </p>

        <div class="contact-wrap">
          <div class="card contact-box">
            <h3>What to Include</h3>
            <p>Ask for the move date, pickup and drop-off location, item type, and any special instructions.</p>
            <ul class="contact-list">
              <li><strong>Business Name:</strong> Zuloson Transportation LLC</li>
              <li><strong>Service Type:</strong> Residential, office, or delivery</li>
              <li><strong>Coverage:</strong> Update with your exact service area</li>
              <li><strong>Response Time:</strong> Replace with your estimate</li>
            </ul>
          </div>

          <div class="card quote-box">
            <h3>Quote Form</h3>
            <form>
              <input type="text" placeholder="Full Name" />
              <input type="tel" placeholder="Phone Number" />
              <input type="email" placeholder="Email Address" />
              <select>
                <option>Select Service Type</option>
                <option>Residential Move</option>
                <option>Furniture Delivery</option>
                <option>Office Move</option>
                <option>Other Transportation Need</option>
              </select>
              <textarea placeholder="Tell us what you need moved, pickup/drop-off locations, and your preferred date."></textarea>
              <button type="submit" class="btn btn-primary">Submit Request</button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="container">
        <h2 class="section-title">Contact Us</h2>
        <p class="section-copy">Ready to move? Reach out and let’s get your transportation needs handled.</p>

        <div class="contact-wrap">
          <div class="card contact-box">
            <h3>Business Information</h3>
            <ul class="contact-list">
              <li><strong>Company:</strong> Zuloson Transportation LLC</li>
              <li><strong>Phone:</strong> Replace with business phone number</li>
              <li><strong>Email:</strong> Replace with business email</li>
              <li><strong>Location:</strong> Replace with business address or service area</li>
              <li><strong>Hours:</strong> Replace with business hours</li>
            </ul>
          </div>

          <div class="card contact-box">
            <h3>Need It Fast?</h3>
            <p>
              Add your real business number to the call button in the header and update this section with the best way
              for customers to reach you quickly.
            </p>
            <div class="hero-actions" style="margin-top: 1rem; margin-bottom: 0;">
              <a class="btn btn-primary" href="tel:+14050000000">Call for Service</a>
              <a class="btn btn-secondary" href="mailto:yourbusiness@email.com">Email Us</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <p>© 2026 Zuloson Transportation LLC. All rights reserved.</p>
    </div>
  </footer>

  <script>
    const navToggle = document.querySelector('.nav-toggle');
    const navMenu = document.querySelector('.nav-menu');
    const navLinks = document.querySelectorAll('.nav-menu a');

    navToggle?.addEventListener('click', () => {
      const isOpen = navMenu.classList.toggle('open');
      navToggle.setAttribute('aria-expanded', String(isOpen));
    });

    navLinks.forEach(link => {
      link.addEventListener('click', () => {
        navMenu.classList.remove('open');
        navToggle?.setAttribute('aria-expanded', 'false');
      });
    });
  </script>
</body>
</html>
