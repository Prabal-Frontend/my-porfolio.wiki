<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Portfolio — Prabal Yadav</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <!-- Bootstrap 5 -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">

  <style>
    :root {
      --bg: #0b0f19;
      --card: #10172a;
      --text: #e6e9ef;
      --muted: #b6c2d9;
      --brand: #6c8cff;
      --brand-2: #22d3ee;
      --shadow: 0 10px 30px rgba(0,0,0,.25);
      --radius: 22px;
      --ring: 0 0 0 .25rem rgba(108, 140, 255, .35);
    }
    [data-theme="light"] {
      --bg: #f7f8fb;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --brand: #3b82f6;
      --brand-2: #06b6d4;
      --shadow: 0 10px 30px rgba(2, 6, 23, .08);
      --ring: 0 0 0 .25rem rgba(59, 130, 246, .25);
    }
    html, body { height: 100%; scroll-behavior: smooth; }
    body {
      font-family: 'Poppins', sans-serif;
      background: radial-gradient(1200px 600px at 80% -10%, rgba(108,140,255,.15), transparent 60%),
                  radial-gradient(900px 500px at -10% 20%, rgba(34,211,238,.15), transparent 60%), var(--bg);
      color: var(--text);
    }
    .glass {
      background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02));
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255,255,255,.12);
      box-shadow: var(--shadow);
      border-radius: var(--radius);
    }
    .btn-brand {
      --bs-btn-color: #fff; --bs-btn-bg: var(--brand); --bs-btn-border-color: var(--brand);
      --bs-btn-hover-bg: #5775ff; --bs-btn-hover-border-color: #5775ff;
      border-radius: 999px; padding: .7rem 1.2rem; font-weight: 600;
      box-shadow: 0 6px 20px rgba(108,140,255,.35);
    }
    .btn-ghost { border-radius: 999px; padding: .7rem 1.2rem; font-weight: 600; }
    .section { padding: 100px 0; }
    .max-w-2xl { max-width: 1120px; }
    .tag { display: inline-block; padding: .35rem .75rem; border-radius: 999px; font-size: .8rem; background: rgba(108,140,255,.15); border: 1px solid rgba(108,140,255,.25); }
    .headline { font-weight: 700; letter-spacing: -.02em; }
    .navbar { backdrop-filter: blur(8px); background: rgba(0,0,0,.2); }
    .navbar-light { background: rgba(255,255,255,.6); }
    .hero { padding-top: 120px; padding-bottom: 80px; }
    .hero .avatar {
      width: 120px; height: 120px; border-radius: 50%;
      background: linear-gradient(135deg, var(--brand), var(--brand-2));
      display: grid; place-items: center; font-size: 48px; color: white;
      border: 4px solid rgba(255,255,255,.25);
    }
    .floating { animation: float 6s ease-in-out infinite; }
    @keyframes float { 0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)} }
    .card-custom { background: var(--card); border: 1px solid rgba(255,255,255,.08); border-radius: var(--radius); box-shadow: var(--shadow); transition:.25s; }
    .card-custom:hover { transform: translateY(-4px); }
    .skill { background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.02)); border: 1px solid rgba(255,255,255,.12); border-radius: 14px; padding: 12px 14px; font-weight: 600; }
    .project-cover img { width: 100%; height: 220px; object-fit: cover; transition: transform .6s ease; }
    .project:hover .project-cover img { transform: scale(1.06); }
    .timeline { position: relative; }
    .timeline::before { content: ""; position: absolute; left: 18px; top: 0; bottom: 0; width: 2px; background: linear-gradient(var(--brand), transparent); }
    .timeline-item { position: relative; padding-left: 56px; margin-bottom: 24px; }
    .timeline-item::before { content: ""; position: absolute; left: 10px; top: 6px; width: 16px; height: 16px; border-radius: 50%; background: var(--brand); box-shadow: 0 0 0 4px rgba(108,140,255,.25); }
    .footer { border-top: 1px solid rgba(255,255,255,.08); }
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

  <!-- Hero -->
  <header class="hero">
    <div class="container max-w-2xl">
      <div class="row align-items-center g-4">
        <div class="col-lg-6">
         
          <h1 class="display-5 headline mt-3">Hi, I'm <span class="text-primary">Prabal Yadav</span> — Front-End Developer & Designer</h1>
          <p class="lead text-secondary">I craft sleek, responsive web experiences with a focus on performance and delightful interactions.</p>
          <div class="d-flex gap-3 mt-3">
            <a href="#projects" class="btn btn-brand">View Projects</a>
            <a href="#contact" class="btn btn-outline-light btn-ghost">Contact</a>
          </div>
        </div>
        <div class="col-lg-6 text-center">
          <div class="glass p-4 floating">
            <div class="avatar mx-auto mb-3"><i class="bi bi-code-slash"></i></div>
            <div class="row g-3">
              <div class="col-4"><div class="skill">HTML</div></div>
              <div class="col-4"><div class="skill">CSS</div></div>
              <div class="col-4"><div class="skill">Bootstrap</div></div>
              <div class="col-4"><div class="skill">JavaScript</div></div>
              <div class="col-4"><div class="skill">SQL</div></div>
              <div class="col-4"><div class="skill">MySQL</div></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- About -->
  <section id="about" class="section">
    <div class="container max-w-2xl">
      <div class="row g-4 align-items-center">
        <div class="col-lg-6">
          <img class="project-cover" src="https://images.unsplash.com/photo-1526378722484-bd91ca387e72?w=1200" alt="workspace">
        </div>
        <div class="col-lg-6">
          <h2 class="headline mb-3">About Me</h2>
          <p class="text-secondary">I'm a developer with a passion for turning ideas into beautiful, functional interfaces. I care about accessibility, micro-interactions, and clean code.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills" class="section">
    <div class="container max-w-2xl">
      <h2 class="headline mb-4">Skills</h2>
      <div class="row g-3">
        <div class="col-md-4"><div class="card-custom p-4"><strong>HTML5</strong><div class="progress"><div class="progress-bar" style="width:95%"></div></div></div></div>
        <div class="col-md-4"><div class="card-custom p-4"><strong>CSS3</strong><div class="progress"><div class="progress-bar" style="width:85%"></div></div></div></div>
        <div class="col-md-4"><div class="card-custom p-4"><strong>Bootstrap</strong><div class="progress"><div class="progress-bar" style="width:90%"></div></div></div></div>
        <div class="col-md-4"><div class="card-custom p-4"><strong>JavaScript</strong><div class="progress"><div class="progress-bar" style="width:75%"></div></div></div></div>
        <div class="col-md-4"><div class="card-custom p-4"><strong>MySQL</strong><div class="progress"><div class="progress-bar" style="width:80%"></div></div></div></div>
        <div class="col-md-4"><div class="card-custom p-4"><strong>SQL</strong><div class="progress"><div class="progress-bar" style="width:75%"></div></div></div></div>
      </div>
    </div>
  </section>

  <!-- Projects -->
  <section id="projects" class="section">
    <div class="container max-w-2xl">
      <h2 class="headline mb-4">Projects</h2>
      <!-- Example Project -->
      <div class="row g-4">
        <div class="col-md-6"><div class="card-custom p-3"><h5>Landing Page Redesign</h5></div></div>
        <div class="col-md-6"><div class="card-custom p-3"><h5>Dashboard UI Kit</h5></div></div>
      </div>
    </div>
  </section>

  <!-- Experience -->
  <section id="experience" class="section">
    <div class="container max-w-2xl">
      <h2 class="headline mb-4">Experience</h2>
      <div class="timeline">
        <div class="timeline-item"><h5>Front-End Developer — Eucoders</h5><small>Jan 2024 – 2025</small></div>
        <div class="timeline-item"><h5>Web Designer — Freelancer</h5><small>Aug 2022 – Dec 2023</small></div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <div class="container max-w-2xl">
      <h2 class="headline mb-3">Let's build something</h2>
      <p class="text-secondary">Have a project in mind? Send me a message.</p>
      <ul class="list-unstyled">
        <li><i class="bi bi-geo-alt"></i> Kanpur, India</li>
        <li><i class="bi bi-envelope"></i> prabalyadav82@gmail.com</li>
        <li><i class="bi bi-telephone"></i> +91 8090881246</li>
      </ul>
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

