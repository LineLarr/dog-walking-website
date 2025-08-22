# dog-walking-website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Paws on the Go - Dog Walking Services</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      line-height: 1.6;
      background: #fdfdfd;
      color: #333;
    }
    header {
      background: #4CAF50;
      color: white;
      padding: 20px 0;
      text-align: center;
    }
    header h1 {
      margin: 0;
    }
    nav {
      margin-top: 10px;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    section {
      padding: 40px 20px;
      max-width: 900px;
      margin: auto;
    }
    .services, .contact {
      background: #f4f4f4;
      border-radius: 8px;
      padding: 20px;
      margin-top: 20px;
    }
    h2 {
      color: #4CAF50;
    }
    .testimonial {
      font-style: italic;
      margin: 10px 0;
    }
    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
    button {
      background: #4CAF50;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      font-size: 1em;
      cursor: pointer;
    }
    button:hover {
      background: #45a049;
    }
    .center {
      text-align: center;
    }
  </style>
</head>
<body>

  <header>
    <h1>🐾 Paws on the Go</h1>
    <p>Loving, reliable dog walking in [Your City]</p>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#testimonials">Testimonials</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="about">
    <h2>About Me</h2>
    <p>Hello! I’m [Your Name], a passionate dog lover dedicated to keeping your furry friends happy and healthy. 
    Whether you’re at work or away for the day, I’ll make sure your dog gets the exercise and love they deserve.</p>
  </section>

  <section id="services" class="services">
    <h2>Services & Pricing</h2>
    <ul>
      <li>🐕 30-minute walk – $25</li>
      <li>🐕 60-minute walk – $40</li>
      <li>🐾 Puppy potty break (15 min) – $15</li>
    </ul>
    <p>*Discounts available for weekly bookings*</p>
  </section>

  <section id="testimonials">
    <h2>Happy Clients</h2>
    <p class="testimonial">“My Labrador absolutely loves [Your Name]! She’s more excited to see them than me sometimes!” – Sarah M.</p>
    <p class="testimonial">“Reliable, friendly, and always on time. Couldn’t ask for a better dog walker.” – James K.</p>
  </section>

  <section id="contact" class="contact">
    <h2>Contact Me</h2>
    <p>📞 Phone: [Your Phone Number]</p>
    <p>📧 Email: [Your Email Address]</p>
    <p>📍 Serving: [Your Area]</p>
    <div class="center">
      <button onclick="window.location.href='mailto:youremail@example.com'">Book a Walk</button>
    </div>
  </section>

  <footer>
    <p>© 2025 Paws on the Go – Dog Walking Services</p>
  </footer>

</body>
</html>
