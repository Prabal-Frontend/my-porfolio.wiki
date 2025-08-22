<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About Me - Portfolio</title>

 <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <!-- Bootstrap 5 -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">

  <style>
    /* Theme Variables */
    :root {
      --bg: linear-gradient(135deg, #141E30, #243B55);
      --text: #fff;
      --card-bg: rgba(255,255,255,0.05);
      --btn-bg: linear-gradient(45deg, #00c6ff, #0072ff);
      --btn-text: #fff;
      --nav-bg: rgba(0,0,0,0.4);
    }
    [data-theme="light"] {
      --bg: #f7f9fc;
      --text: #222;
      --card-bg: #fff;
      --btn-bg: linear-gradient(45deg, #0072ff, #00c6ff);
      --btn-text: #fff;
      --nav-bg: rgba(255,255,255,0.8);
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: var(--bg);
      color: var(--text);
      overflow-x: hidden;
      transition: background 0.5s, color 0.5s;
    }

    /* Navbar */
    nav {
      background: var(--nav-bg);
      backdrop-filter: blur(10px);
      transition: background 0.3s ease;
    }
    .navbar-light {
      background: rgba(255,255,255,.6) !important;
    }

    .section {
      padding: 100px 0;
    }
    .headline {
      font-weight: 700;
      font-size: 3rem;
      background: linear-gradient(45deg, #00c6ff, #0072ff);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      text-align: center;
    }
    .about-card {
      background: var(--card-bg);
      border-radius: 20px;
      padding: 40px;
      box-shadow: 0 15px 30px rgba(0,0,0,0.5);
      transition: transform 0.5s ease, box-shadow 0.5s ease, background 0.5s;
      perspective: 1000px;
    }
    .about-card:hover {
      transform: rotateY(10deg) rotateX(5deg) scale(1.02);
      box-shadow: 0 25px 50px rgba(0,0,0,0.7);
    }
    .about-img {
      width: 180px;
      height: 180px;
      object-fit: cover;
      border-radius: 50%;
      border: 4px solid #00c6ff;
      margin-bottom: 20px;
      transition: transform 0.6s ease;
    }
    .about-card:hover .about-img {
      transform: rotateY(360deg);
    }
    .btn-custom {
      background: var(--btn-bg);
      border: none;
      color: var(--btn-text);
      padding: 12px 30px;
      font-weight: 600;
      border-radius: 30px;
      transition: all 0.3s ease;
      text-decoration: none;
    }
    .btn-custom:hover {
      transform: scale(1.05);
      box-shadow: 0 8px 25px rgba(0,114,255,0.6);
    }

    .btn-brand {
      --bs-btn-color: #fff; --bs-btn-bg: var(--brand); --bs-btn-border-color: var(--brand);
      --bs-btn-hover-bg: #5775ff; --bs-btn-hover-border-color: #5775ff;
      border-radius: 999px; padding: .7rem 1.2rem; font-weight: 600;
      box-shadow: 0 6px 20px rgba(108,140,255,.35);
    }
  </style>
</head>
<body>
<!-- Navbar -->
  <nav id="nav" class="navbar navbar-expand-lg fixed-top bg-light">
    <div class="container">
      <a class="navbar-brand fw-bold" href="index.html">PortFolio</a>
      <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navMenu">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navMenu">
        <ul class="navbar-nav ms-auto gap-lg-3">
          <li class="nav-item"><a class="nav-link" href="About.html">About</a></li>
          <li class="nav-item"><a class="nav-link" href="Skills.html">Skills</a></li>
          <li class="nav-item"><a class="nav-link" href="Project.html">Projects</a></li>
          <li class="nav-item"><a class="nav-link" href="Experiance.html">Experience</a></li>
          <li class="nav-item"><a class="nav-link" href="Contact.html">Contact</a></li>
        </ul>
        <div class="d-flex ms-lg-3 gap-2">
          <button id="themeToggle" class="btn btn-sm btn-light btn-ghost"><i class="bi bi-moon-stars"></i></button>
          <a href="Contact.html" class="btn btn-sm btn-brand">Hire Me</a>
        </div>
      </div>
    </div>
  </nav>


  <!-- About Section -->
  <section class="section">
    <div class="container">
      <h1 class="headline mb-5">About Me</h1>
      <div class="row justify-content-center">
        <div class="col-md-8">
          <div class="about-card text-center">
            <h2 class="fw-bold">Prabal Yadav</h2>
            <p class="lead">💻 Front-End Developer & Designer | 🎨 Passionate About Modern Web Experiences</p>
            <p>I specialize in creating beautiful, responsive, and interactive websites using HTML, CSS, JavaScript, and modern frameworks. With a strong eye for design and detail, I bring creativity and functionality together to deliver outstanding digital experiences.</p>
            <p>When I’m not coding, I love exploring new technologies, learning 3D web animations, and working on projects that inspire creativity.MDN </p>
            <a href="Contact.html" class="btn-custom mt-3">Hire Me</a>
          </div>
        </div>
      </div>
    </div>
  </section>

    <!-- Footer -->
  <footer class="footer py-4">
    <div class="container d-flex justify-content-between">
      <span class="small">© <span id="year"></span> Prabal Yadav. All rights reserved.</span>
      <a href="#" class="btn btn-sm btn-dark btn-outline-light"><i class="bi bi-arrow-up"></i> Back to top</a>
    </div>
  </footer>

  <!-- Scripts -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  <script>
    // Theme Toggle
    const themeToggle = document.getElementById('themeToggle');
    const root = document.documentElement;
    themeToggle.addEventListener('click', () => {
      const next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      root.setAttribute('data-theme', next);
      localStorage.setItem('theme', next);
      themeToggle.innerHTML = next === 'dark' ? '<i class="bi bi-moon-stars"></i>' : '<i class="bi bi-sun"></i>';
    });

    // Sticky navbar style switch
    const nav = document.getElementById('nav');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 12) nav.classList.add('navbar-light');
      else nav.classList.remove('navbar-light');
    });

    // Year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
