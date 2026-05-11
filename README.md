<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Carlos Manuel Pérez González | Data Analyst & Programmer</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #111118;
    --card: #16161f;
    --border: #2a2a3a;
    --accent: #00e5ff;
    --accent2: #7c3aed;
    --accent3: #f59e0b;
    --text: #e8e8f0;
    --muted: #6b6b85;
    --green: #10b981;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Mono', monospace;
    overflow-x: hidden;
  }

  /* NOISE TEXTURE */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 1000;
    opacity: 0.4;
  }

  /* LANG TOGGLE */
  .lang-toggle {
    position: fixed;
    top: 1.5rem;
    right: 1.5rem;
    z-index: 999;
    display: flex;
    gap: 0.25rem;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 2rem;
    padding: 0.25rem;
  }
  .lang-btn {
    padding: 0.35rem 0.9rem;
    border-radius: 2rem;
    border: none;
    background: transparent;
    color: var(--muted);
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    cursor: pointer;
    transition: all 0.2s;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }
  .lang-btn.active {
    background: var(--accent);
    color: #000;
    font-weight: 500;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 1.2rem 4rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    backdrop-filter: blur(20px);
    background: rgba(10,10,15,0.8);
    border-bottom: 1px solid rgba(42,42,58,0.5);
  }
  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1.1rem;
    color: var(--accent);
    letter-spacing: -0.02em;
  }
  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }
  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--accent); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 8rem 4rem 4rem;
    position: relative;
    overflow: hidden;
  }

  .hero-grid-bg {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,229,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,229,255,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
  }

  .hero-glow {
    position: absolute;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(0,229,255,0.06) 0%, transparent 70%);
    top: 50%; left: 60%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }
  .hero-glow2 {
    position: absolute;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(124,58,237,0.08) 0%, transparent 70%);
    top: 20%; left: 10%;
    pointer-events: none;
  }

  .hero-content {
    position: relative;
    z-index: 2;
    max-width: 750px;
  }

  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: rgba(0,229,255,0.08);
    border: 1px solid rgba(0,229,255,0.2);
    border-radius: 2rem;
    padding: 0.4rem 1rem;
    font-size: 0.7rem;
    color: var(--accent);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    margin-bottom: 2rem;
    animation: fadeUp 0.6s ease both;
  }
  .hero-tag::before {
    content: '';
    width: 6px; height: 6px;
    background: var(--green);
    border-radius: 50%;
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(1.3); }
  }

  .hero-name {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(3rem, 7vw, 5.5rem);
    line-height: 0.95;
    letter-spacing: -0.04em;
    margin-bottom: 1.5rem;
    animation: fadeUp 0.6s 0.1s ease both;
  }
  .hero-name .accent { color: var(--accent); }
  .hero-name .dim { color: var(--muted); }

  .hero-title {
    font-family: 'Instrument Serif', serif;
    font-style: italic;
    font-size: clamp(1.2rem, 2.5vw, 1.8rem);
    color: var(--accent3);
    margin-bottom: 1.5rem;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .hero-desc {
    font-size: 0.85rem;
    color: var(--muted);
    line-height: 1.8;
    max-width: 520px;
    margin-bottom: 2.5rem;
    animation: fadeUp 0.6s 0.3s ease both;
  }

  .hero-btns {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    animation: fadeUp 0.6s 0.4s ease both;
  }

  .btn-primary {
    padding: 0.8rem 2rem;
    background: var(--accent);
    color: #000;
    border: none;
    border-radius: 0.4rem;
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    cursor: pointer;
    text-decoration: none;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-primary:hover { background: #fff; transform: translateY(-2px); }

  .btn-outline {
    padding: 0.8rem 2rem;
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 0.4rem;
    font-family: 'DM Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    cursor: pointer;
    text-decoration: none;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-outline:hover { border-color: var(--accent); color: var(--accent); transform: translateY(-2px); }

  .hero-stats {
    position: absolute;
    right: 4rem;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
    z-index: 2;
    animation: fadeUp 0.6s 0.5s ease both;
  }

  .stat-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 0.75rem;
    padding: 1.2rem 1.5rem;
    text-align: center;
    min-width: 120px;
  }
  .stat-num {
    font-family: 'Syne', sans-serif;
    font-size: 2rem;
    font-weight: 800;
    color: var(--accent);
    display: block;
  }
  .stat-label {
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-top: 0.25rem;
    display: block;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* SECTIONS */
  section {
    padding: 6rem 4rem;
    position: relative;
  }

  .section-label {
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(2rem, 4vw, 3rem);
    letter-spacing: -0.03em;
    margin-bottom: 3rem;
    line-height: 1.1;
  }

  /* SKILLS */
  .skills-section { background: var(--surface); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }

  .skill-category {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 1rem;
    padding: 2rem;
    transition: border-color 0.3s, transform 0.3s;
  }
  .skill-category:hover {
    border-color: var(--accent);
    transform: translateY(-4px);
  }

  .skill-cat-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
    display: block;
  }

  .skill-cat-name {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    margin-bottom: 0.25rem;
  }

  .skill-cat-desc {
    font-size: 0.72rem;
    color: var(--muted);
    margin-bottom: 1.5rem;
    line-height: 1.6;
  }

  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  .skill-tag {
    background: rgba(0,229,255,0.07);
    border: 1px solid rgba(0,229,255,0.15);
    color: var(--accent);
    padding: 0.3rem 0.75rem;
    border-radius: 2rem;
    font-size: 0.68rem;
    letter-spacing: 0.05em;
  }

  .skill-tag.purple {
    background: rgba(124,58,237,0.07);
    border-color: rgba(124,58,237,0.2);
    color: #a78bfa;
  }

  .skill-tag.amber {
    background: rgba(245,158,11,0.07);
    border-color: rgba(245,158,11,0.2);
    color: var(--accent3);
  }

  /* SKILL BARS */
  .skill-bars { margin-top: 3rem; }
  .skill-bar-item { margin-bottom: 1.5rem; }
  .skill-bar-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 0.5rem;
    font-size: 0.75rem;
  }
  .skill-bar-name { color: var(--text); }
  .skill-bar-pct { color: var(--accent); }
  .skill-bar-track {
    height: 4px;
    background: var(--border);
    border-radius: 2px;
    overflow: hidden;
  }
  .skill-bar-fill {
    height: 100%;
    border-radius: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    animation: barFill 1.5s ease both;
    animation-play-state: paused;
  }
  .skill-bar-fill.animated { animation-play-state: running; }

  @keyframes barFill {
    from { width: 0%; }
  }

  /* PROJECTS */
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 1.5rem;
  }

  .project-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 1rem;
    padding: 2rem;
    position: relative;
    overflow: hidden;
    transition: all 0.3s;
    cursor: pointer;
  }
  .project-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    opacity: 0;
    transition: opacity 0.3s;
  }
  .project-card:hover {
    border-color: rgba(0,229,255,0.3);
    transform: translateY(-6px);
    box-shadow: 0 20px 60px rgba(0,0,0,0.4), 0 0 40px rgba(0,229,255,0.05);
  }
  .project-card:hover::before { opacity: 1; }

  .project-num {
    font-family: 'Syne', sans-serif;
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 0.2em;
    margin-bottom: 1rem;
  }

  .project-title {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1.2rem;
    margin-bottom: 0.75rem;
    line-height: 1.2;
  }

  .project-desc {
    font-size: 0.78rem;
    color: var(--muted);
    line-height: 1.7;
    margin-bottom: 1.5rem;
  }

  .project-tech {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 1.5rem;
  }

  .tech-pill {
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--muted);
    padding: 0.2rem 0.6rem;
    border-radius: 0.25rem;
    font-size: 0.65rem;
    letter-spacing: 0.05em;
  }

  .project-arrow {
    color: var(--accent);
    font-size: 1.2rem;
    transition: transform 0.2s;
    display: inline-block;
  }
  .project-card:hover .project-arrow { transform: translateX(4px); }

  /* EXPERIENCE */
  .experience-section { background: var(--surface); }

  .timeline {
    position: relative;
    padding-left: 2rem;
  }
  .timeline::before {
    content: '';
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(180deg, var(--accent), transparent);
  }

  .timeline-item {
    position: relative;
    margin-bottom: 3rem;
    padding-left: 2rem;
  }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -2.3rem;
    top: 0.4rem;
    width: 10px; height: 10px;
    background: var(--accent);
    border-radius: 50%;
    box-shadow: 0 0 0 3px rgba(0,229,255,0.2);
  }

  .timeline-date {
    font-size: 0.68rem;
    color: var(--accent);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-bottom: 0.5rem;
  }

  .timeline-role {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1.1rem;
    margin-bottom: 0.25rem;
  }

  .timeline-company {
    font-size: 0.78rem;
    color: var(--accent3);
    margin-bottom: 0.75rem;
  }

  .timeline-desc {
    font-size: 0.78rem;
    color: var(--muted);
    line-height: 1.7;
  }

  /* EDUCATION */
  .edu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
  }

  .edu-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 1rem;
    padding: 2rem;
    transition: all 0.3s;
  }
  .edu-card:hover {
    border-color: rgba(124,58,237,0.4);
    transform: translateY(-4px);
  }

  .edu-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
    display: block;
  }

  .edu-degree {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: 1rem;
    margin-bottom: 0.25rem;
  }

  .edu-institution {
    font-size: 0.75rem;
    color: #a78bfa;
    margin-bottom: 0.5rem;
  }

  .edu-year {
    font-size: 0.68rem;
    color: var(--muted);
    letter-spacing: 0.1em;
  }

  /* CONTACT */
  .contact-section {
    background: var(--bg);
    text-align: center;
  }

  .contact-grid {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 3rem;
  }

  .contact-item {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 0.75rem;
    padding: 1.5rem 2rem;
    text-decoration: none;
    color: var(--text);
    transition: all 0.3s;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    font-size: 0.78rem;
  }
  .contact-item:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateY(-4px);
  }
  .contact-icon { font-size: 1.2rem; }

  /* FOOTER */
  footer {
    padding: 2rem 4rem;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.7rem;
    color: var(--muted);
  }

  /* LANG CONTENT */
  .lang-es .en { display: none; }
  .lang-en .es { display: none; }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    .hero { padding: 6rem 1.5rem 3rem; flex-direction: column; }
    .hero-stats { position: static; transform: none; flex-direction: row; flex-wrap: wrap; margin-top: 2rem; }
    section { padding: 4rem 1.5rem; }
    footer { flex-direction: column; gap: 1rem; text-align: center; }
    .lang-toggle { top: 1rem; right: 1rem; }
  }
</style>
</head>
<body class="lang-es">

<!-- LANG TOGGLE -->
<div class="lang-toggle">
  <button class="lang-btn active" onclick="setLang('es')">ES</button>
  <button class="lang-btn" onclick="setLang('en')">EN</button>
</div>

<!-- NAV -->
<nav>
  <div class="nav-logo">CMP<span style="color:var(--muted)">.</span></div>
  <ul class="nav-links">
    <li><a href="#skills" class="es">Habilidades</a><a href="#skills" class="en">Skills</a></li>
    <li><a href="#projects" class="es">Proyectos</a><a href="#projects" class="en">Projects</a></li>
    <li><a href="#experience" class="es">Experiencia</a><a href="#experience" class="en">Experience</a></li>
    <li><a href="#education" class="es">Educación</a><a href="#education" class="en">Education</a></li>
    <li><a href="#contact" class="es">Contacto</a><a href="#contact" class="en">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-grid-bg"></div>
  <div class="hero-glow"></div>
  <div class="hero-glow2"></div>

  <div class="hero-content">
    <div class="hero-tag">
      <span class="es">Disponible para proyectos</span>
      <span class="en">Available for projects</span>
    </div>

    <h1 class="hero-name">
      <span class="dim">Carlos Manuel</span><br>
      <span class="accent">Pérez</span><br>
      <span>González</span>
    </h1>

    <p class="hero-title">
      <span class="es">Analista de Datos & Programador</span>
      <span class="en">Data Analyst & Programmer</span>
    </p>

    <p class="hero-desc">
      <span class="es">Transformo datos complejos en decisiones estratégicas. Especializado en análisis de datos, visualización y desarrollo de software, con pasión por construir soluciones que generan impacto real.</span>
      <span class="en">I transform complex data into strategic decisions. Specialized in data analysis, visualization and software development, with a passion for building solutions that generate real impact.</span>
    </p>

    <div class="hero-btns">
      <a href="#projects" class="btn-primary">
        <span class="es">Ver Proyectos</span>
        <span class="en">View Projects</span>
      </a>
      <a href="#contact" class="btn-outline">
        <span class="es">Contactar</span>
        <span class="en">Contact Me</span>
      </a>
    </div>
  </div>

  <div class="hero-stats">
    <div class="stat-card">
      <span class="stat-num">3+</span>
      <span class="stat-label es">Años exp.</span>
      <span class="stat-label en">Yrs exp.</span>
    </div>
    <div class="stat-card">
      <span class="stat-num">10+</span>
      <span class="stat-label es">Proyectos</span>
      <span class="stat-label en">Projects</span>
    </div>
    <div class="stat-card">
      <span class="stat-num">5+</span>
      <span class="stat-label es">Tecnologías</span>
      <span class="stat-label en">Technologies</span>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="skills-section">
  <p class="section-label es">Habilidades Técnicas</p>
  <p class="section-label en">Technical Skills</p>
  <h2 class="section-title">
    <span class="es">Mi Stack Tecnológico</span>
    <span class="en">My Tech Stack</span>
  </h2>

  <div class="skills-grid">
    <div class="skill-category">
      <span class="skill-cat-icon">🐍</span>
      <div class="skill-cat-name">Python</div>
      <p class="skill-cat-desc es">Análisis de datos, automatización y machine learning con las principales librerías del ecosistema.</p>
      <p class="skill-cat-desc en">Data analysis, automation and machine learning with the main ecosystem libraries.</p>
      <div class="skill-tags">
        <span class="skill-tag">Pandas</span>
        <span class="skill-tag">NumPy</span>
        <span class="skill-tag">Matplotlib</span>
        <span class="skill-tag">Seaborn</span>
        <span class="skill-tag">Scikit-learn</span>
      </div>
    </div>

    <div class="skill-category">
      <span class="skill-cat-icon">📊</span>
      <div class="skill-cat-name">Excel / Power BI</div>
      <p class="skill-cat-desc es">Dashboards interactivos, reportes ejecutivos y análisis avanzado de datos empresariales.</p>
      <p class="skill-cat-desc en">Interactive dashboards, executive reports and advanced business data analysis.</p>
      <div class="skill-tags">
        <span class="skill-tag amber">Power BI</span>
        <span class="skill-tag amber">Excel Avanzado</span>
        <span class="skill-tag amber">Pivot Tables</span>
        <span class="skill-tag amber">DAX</span>
        <span class="skill-tag amber">Power Query</span>
      </div>
    </div>

    <div class="skill-category">
      <span class="skill-cat-icon">🌐</span>
      <div class="skill-cat-name">JavaScript / Web</div>
      <p class="skill-cat-desc es">Desarrollo frontend, visualizaciones interactivas y aplicaciones web modernas.</p>
      <p class="skill-cat-desc en">Frontend development, interactive visualizations and modern web applications.</p>
      <div class="skill-tags">
        <span class="skill-tag purple">JavaScript</span>
        <span class="skill-tag purple">HTML5</span>
        <span class="skill-tag purple">CSS3</span>
        <span class="skill-tag purple">D3.js</span>
        <span class="skill-tag purple">React</span>
      </div>
    </div>
  </div>

  <div class="skill-bars" style="max-width: 600px; margin-top: 3rem;">
    <div class="skill-bar-item">
      <div class="skill-bar-header">
        <span class="skill-bar-name">Python</span>
        <span class="skill-bar-pct">85%</span>
      </div>
      <div class="skill-bar-track">
        <div class="skill-bar-fill" style="width:85%"></div>
      </div>
    </div>
    <div class="skill-bar-item">
      <div class="skill-bar-header">
        <span class="skill-bar-name">Excel / Power BI</span>
        <span class="skill-bar-pct">90%</span>
      </div>
      <div class="skill-bar-track">
        <div class="skill-bar-fill" style="width:90%"></div>
      </div>
    </div>
    <div class="skill-bar-item">
      <div class="skill-bar-header">
        <span class="skill-bar-name">JavaScript / Web</span>
        <span class="skill-bar-pct">75%</span>
      </div>
      <div class="skill-bar-track">
        <div class="skill-bar-fill" style="width:75%"></div>
      </div>
    </div>
    <div class="skill-bar-item">
      <div class="skill-bar-header">
        <span class="skill-bar-name">Data Analysis</span>
        <span class="skill-bar-pct">88%</span>
      </div>
      <div class="skill-bar-track">
        <div class="skill-bar-fill" style="width:88%"></div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <p class="section-label es">Portafolio</p>
  <p class="section-label en">Portfolio</p>
  <h2 class="section-title">
    <span class="es">Proyectos Destacados</span>
    <span class="en">Featured Projects</span>
  </h2>

  <div class="projects-grid">
    <div class="project-card">
      <div class="project-num">01 / PROJECT</div>
      <h3 class="project-title es">Dashboard de Ventas Empresarial</h3>
      <h3 class="project-title en">Enterprise Sales Dashboard</h3>
      <p class="project-desc es">Dashboard interactivo en Power BI que consolida KPIs de ventas, análisis por región y tendencias históricas para la toma de decisiones ejecutivas.</p>
      <p class="project-desc en">Interactive Power BI dashboard consolidating sales KPIs, regional analysis and historical trends for executive decision-making.</p>
      <div class="project-tech">
        <span class="tech-pill">Power BI</span>
        <span class="tech-pill">Excel</span>
        <span class="tech-pill">DAX</span>
        <span class="tech-pill">SQL</span>
      </div>
      <span class="project-arrow">→</span>
    </div>

    <div class="project-card">
      <div class="project-num">02 / PROJECT</div>
      <h3 class="project-title es">Análisis Predictivo con Python</h3>
      <h3 class="project-title en">Predictive Analysis with Python</h3>
      <p class="project-desc es">Modelo de regresión para predicción de demanda usando Pandas, Scikit-learn y Matplotlib. Incluye limpieza de datos y visualización de resultados.</p>
      <p class="project-desc en">Regression model for demand forecasting using Pandas, Scikit-learn and Matplotlib. Includes data cleaning and results visualization.</p>
      <div class="project-tech">
        <span class="tech-pill">Python</span>
        <span class="tech-pill">Pandas</span>
        <span class="tech-pill">Scikit-learn</span>
        <span class="tech-pill">Matplotlib</span>
      </div>
      <span class="project-arrow">→</span>
    </div>

    <div class="project-card">
      <div class="project-num">03 / PROJECT</div>
      <h3 class="project-title es">Aplicación Web de Visualización</h3>
      <h3 class="project-title en">Data Visualization Web App</h3>
      <p class="project-desc es">Aplicación web interactiva para explorar y visualizar datasets en tiempo real. Desarrollada con JavaScript y D3.js con interfaz moderna y responsiva.</p>
      <p class="project-desc en">Interactive web application for exploring and visualizing datasets in real time. Built with JavaScript and D3.js with modern, responsive interface.</p>
      <div class="project-tech">
        <span class="tech-pill">JavaScript</span>
        <span class="tech-pill">D3.js</span>
        <span class="tech-pill">HTML5</span>
        <span class="tech-pill">CSS3</span>
      </div>
      <span class="project-arrow">→</span>
    </div>

    <div class="project-card">
      <div class="project-num">04 / PROJECT</div>
      <h3 class="project-title es">Automatización de Reportes</h3>
      <h3 class="project-title en">Report Automation System</h3>
      <p class="project-desc es">Script Python para automatización de reportes semanales: extracción de datos, transformación y generación automática de informes en Excel con gráficos.</p>
      <p class="project-desc en">Python script for weekly report automation: data extraction, transformation and automatic Excel report generation with charts.</p>
      <div class="project-tech">
        <span class="tech-pill">Python</span>
        <span class="tech-pill">openpyxl</span>
        <span class="tech-pill">Pandas</span>
        <span class="tech-pill">Excel</span>
      </div>
      <span class="project-arrow">→</span>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="experience-section">
  <p class="section-label es">Trayectoria</p>
  <p class="section-label en">Career Path</p>
  <h2 class="section-title">
    <span class="es">Experiencia Laboral</span>
    <span class="en">Work Experience</span>
  </h2>

  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-date es">2023 — Presente</div>
      <div class="timeline-date en">2023 — Present</div>
      <div class="timeline-role es">Analista de Datos</div>
      <div class="timeline-role en">Data Analyst</div>
      <div class="timeline-company es">Santo Domingo, República Dominicana</div>
      <div class="timeline-company en">Santo Domingo, Dominican Republic</div>
      <p class="timeline-desc es">Análisis y visualización de datos para soporte en toma de decisiones. Desarrollo de dashboards en Power BI y automatización de reportes con Python.</p>
      <p class="timeline-desc en">Data analysis and visualization for decision-making support. Power BI dashboard development and report automation with Python.</p>
    </div>

    <div class="timeline-item">
      <div class="timeline-date">2021 — 2023</div>
      <div class="timeline-role es">Desarrollador Web</div>
      <div class="timeline-role en">Web Developer</div>
      <div class="timeline-company es">Proyectos Freelance</div>
      <div class="timeline-company en">Freelance Projects</div>
      <p class="timeline-desc es">Desarrollo de sitios web y aplicaciones con HTML, CSS y JavaScript. Implementación de interfaces responsivas y optimización de rendimiento.</p>
      <p class="timeline-desc en">Website and application development using HTML, CSS and JavaScript. Responsive interface implementation and performance optimization.</p>
    </div>

    <div class="timeline-item">
      <div class="timeline-date">2020 — 2021</div>
      <div class="timeline-role es">Asistente de Análisis</div>
      <div class="timeline-role en">Analysis Assistant</div>
      <div class="timeline-company es">Proyecto Universitario</div>
      <div class="timeline-company en">University Project</div>
      <p class="timeline-desc es">Apoyo en recopilación, limpieza y análisis de datos estadísticos. Uso de Excel avanzado para procesamiento y presentación de resultados.</p>
      <p class="timeline-desc en">Support in collection, cleaning and analysis of statistical data. Advanced Excel use for processing and presenting results.</p>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education">
  <p class="section-label es">Formación</p>
  <p class="section-label en">Education</p>
  <h2 class="section-title">
    <span class="es">Educación & Certificaciones</span>
    <span class="en">Education & Certifications</span>
  </h2>

  <div class="edu-grid">
    <div class="edu-card">
      <span class="edu-icon">🎓</span>
      <div class="edu-degree es">Estudiante Universitario</div>
      <div class="edu-degree en">University Student</div>
      <div class="edu-institution es">República Dominicana</div>
      <div class="edu-institution en">Dominican Republic</div>
      <div class="edu-year">2020 — 2024</div>
    </div>

    <div class="edu-card">
      <span class="edu-icon">📜</span>
      <div class="edu-degree es">Análisis de Datos con Rstudio</div>
      <div class="edu-degree en">Data Analysis with Python</div>
      <div class="edu-institution">Coursera / Google</div>
      <div class="edu-year">2023</div>
    </div>

        <div class="edu-card">
      <span class="edu-icon">📜</span>
      <div class="edu-degree es">Análisis de Datos con Python</div>
      <div class="edu-degree en">Data Analysis with Python</div>
      <div class="edu-institution">Cursera / IBM</div>
      <div class="edu-year">2023</div>
    </div>

        <div class="edu-card">
      <span class="edu-icon">📜</span>
      <div class="edu-degree es">Cientifico de datos</div>
      <div class="edu-degree en">Data Analysis with Python</div>
      <div class="edu-institution">Indotel  / Talento digital</div>
      <div class="edu-year">2023</div>
    </div>

    <div class="edu-card">
      <span class="edu-icon">📊</span>
      <div class="edu-degree">Microsoft Power BI</div>
      <div class="edu-institution">Daxu latan</div>
      <div class="edu-year">2022</div>
    </div>

    <div class="edu-card">
      <span class="edu-icon">🌐</span>
      <div class="edu-degree es">Desarrollo Web Full Stack</div>
      <div class="edu-degree en">Full Stack Web Development</div>
      <div class="edu-institution">freeCodeCamp</div>
      <div class="edu-year">2021</div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact-section">
  <p class="section-label es">Trabajemos Juntos</p>
  <p class="section-label en">Let's Work Together</p>
  <h2 class="section-title">
    <span class="es">¿Tienes un proyecto?</span>
    <span class="en">Have a project?</span>
  </h2>
  <p style="font-size:0.85rem; color:var(--muted); max-width:480px; margin:0 auto; line-height:1.7;">
    <span class="es">Estoy disponible para proyectos freelance, colaboraciones y oportunidades de empleo. ¡Conversemos!</span>
    <span class="en">I'm available for freelance projects, collaborations and job opportunities. Let's talk!</span>
  </p>

  <div class="contact-grid">
    <a href="mailto:cp1206545@email.com" class="contact-item">
      <span class="contact-icon">✉️</span>
      <span>cp1206545@email.com</span>
    </a>
    <a href="https://linkedin.com" class="contact-item" target="_blank">
      <span class="contact-icon">💼</span>
      <span>LinkedIn</span>
    </a>
    <a href="https://github.com" class="contact-item" target="_blank">
      <span class="contact-icon">💻</span>
      <span>GitHub</span>
    </a>
    <a href="tel:+18491234567" class="contact-item">
      <span class="contact-icon">📱</span>
      <span>+1 (829)765-8730</span>
    </a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>© 2026 Carlos Manuel Pérez González</span>
  <span style="color:var(--accent)">Data Analyst & Programmer</span>
  <span class="es">Santo Domingo, R.D.</span>
  <span class="en">Santo Domingo, D.R.</span>
</footer>

<script>
  function setLang(lang) {
    document.body.className = 'lang-' + lang;
    document.querySelectorAll('.lang-btn').forEach(btn => btn.classList.remove('active'));
    document.querySelector(`.lang-btn[onclick="setLang('${lang}')"]`).classList.add('active');
  }

  // Animate skill bars on scroll
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.querySelectorAll('.skill-bar-fill').forEach(bar => {
          bar.classList.add('animated');
        });
      }
    });
  }, { threshold: 0.3 });

  const skillsSection = document.querySelector('.skills-section');
  if (skillsSection) observer.observe(skillsSection);
</script>
</body>
</html>
