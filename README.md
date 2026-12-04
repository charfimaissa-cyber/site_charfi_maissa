
<!DOCTYPE html>
<html lang="fr" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portfolio de Charfi Maissa, étudiante en E-Business.">
  <title>Charfi Maissa — Portfolio E-Business</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <style>
    :root {
      --primary: #b56b83;
      --accent: #80566b;
      --secondary: #ead8d0;
      --bg: #f6eee8;
      --text: #302a2a;
      --muted: #746a68;
      --card: rgba(255,255,255,.78);
      --border: rgba(255,255,255,.9);
      --header: rgba(246,238,232,.88);
      --shadow: 0 12px 36px rgba(104,72,68,.12);
      --radius: 24px;
      --font: 'Plus Jakarta Sans', sans-serif;
    }

    [data-theme="dark"] {
      --primary: #e3a0b4;
      --accent: #d7a1b1;
      --secondary: #6e535b;
      --bg: #201b1d;
      --text: #f6ecec;
      --muted: #c2b2b5;
      --card: rgba(48,39,43,.88);
      --border: rgba(255,255,255,.1);
      --header: rgba(32,27,29,.9);
      --shadow: 0 12px 36px rgba(0,0,0,.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 90px;
    }

    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.7;
      transition: background .3s, color .3s;
      overflow-x: hidden;
    }

    a {
      color: var(--accent);
      text-decoration: none;
      transition: .3s;
    }

    a:hover {
      opacity: .78;
    }

    .container {
      width: min(1120px, calc(100% - 40px));
      margin: auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: var(--header);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .logo {
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--primary);
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 22px;
      align-items: center;
    }

    nav a {
      font-size: .9rem;
      font-weight: 600;
      color: var(--text);
    }

    .control {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      border-radius: 999px;
      padding: 9px 13px;
      cursor: pointer;
      font: 600 .85rem var(--font);
    }

    section {
      padding: 82px 0;
    }

    .hero {
      min-height: calc(90vh - 76px);
      display: flex;
      align-items: center;
      text-align: center;
      padding-top: 70px;
    }

    .hero-inner {
      max-width: 800px;
      margin: auto;
    }

    .photo-ring {
      width: 190px;
      height: 190px;
      padding: 5px;
      border-radius: 50%;
      margin: 0 auto 24px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      box-shadow: var(--shadow);
    }

    .photo-ring img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center 25%;
      border-radius: 50%;
      border: 4px solid var(--bg);
    }

    .eyebrow {
      display: inline-block;
      padding: 7px 14px;
      border-radius: 999px;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--accent);
      font-size: .82rem;
      font-weight: 700;
      margin-bottom: 18px;
    }

    h1 {
      font-size: clamp(2.4rem, 6vw, 4.5rem);
      line-height: 1.12;
      letter-spacing: -2px;
      margin-bottom: 18px;
    }

    .gradient {
      background: linear-gradient(120deg, var(--primary), var(--accent));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.08rem;
      max-width: 680px;
      margin: 0 auto 28px;
    }

    .actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 13px 21px;
      border-radius: 999px;
      font: 700 .94rem var(--font);
      border: 1px solid transparent;
      cursor: pointer;
      transition: transform .2s, box-shadow .2s;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: var(--shadow);
    }

    .btn-primary {
      background: var(--primary);
      color: white;
    }

    .btn-outline {
      border-color: var(--primary);
      color: var(--accent);
      background: var(--card);
    }

    h2 {
      text-align: center;
      font-size: clamp(1.8rem, 4vw, 2.7rem);
      letter-spacing: -1px;
      margin-bottom: 14px;
    }

    .section-intro {
      text-align: center;
      color: var(--muted);
      max-width: 650px;
      margin: 0 auto 38px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 20px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 22px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 25px;
      box-shadow: var(--shadow);
      transition: transform .25s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .card h3 {
      font-size: 1.12rem;
      margin-bottom: 10px;
      color: var(--accent);
    }

    .card p,
    .card li {
      color: var(--muted);
      font-size: .94rem;
    }

    .card ul {
      padding-left: 20px;
    }

    .tag-list {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin-top: 15px;
    }

    .tag {
      background: var(--secondary);
      color: #533f42;
      border-radius: 999px;
      padding: 6px 11px;
      font-size: .8rem;
      font-weight: 700;
    }

    [data-theme="dark"] .tag {
      background: #57434a;
      color: #f7e7e9;
    }

    .project-card {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 22px;
    }

    .gallery figure {
      overflow: hidden;
      border-radius: var(--radius);
      background: var(--card);
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
    }

    .gallery img {
      width: 100%;
      height: 350px;
      object-fit: cover;
      display: block;
      transition: transform .35s;
    }

    .gallery figure:hover img {
      transform: scale(1.035);
    }

    figcaption {
      padding: 14px 18px;
      color: var(--muted);
      font-size: .9rem;
    }

    .contact-card {
      text-align: center;
      max-width: 760px;
      margin: auto;
    }

    .contact-card p {
      color: var(--muted);
      margin: 0 auto 24px;
    }

    footer {
      text-align: center;
      padding: 28px 20px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: .88rem;
    }

    @media (max-width: 850px) {
      .nav-wrap {
        flex-wrap: wrap;
        padding: 14px 0;
        justify-content: center;
      }

      nav ul {
        gap: 14px;
        flex-wrap: wrap;
        justify-content: center;
      }

      .grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 600px) {
      .container {
        width: min(100% - 28px, 1120px);
      }

      section {
        padding: 62px 0;
      }

      .grid,
      .grid-2,
      .gallery {
        grid-template-columns: 1fr;
      }

      .gallery img {
        height: auto;
        max-height: 430px;
      }

      .photo-ring {
        width: 160px;
        height: 160px;
      }

      nav ul {
        gap: 10px;
      }

      nav a {
        font-size: .8rem;
      }

      .hero {
        min-height: auto;
        padding: 65px 0;
      }
    }
  </style>
</head>

<body>

<header>
  <div class="container nav-wrap">
    <a class="logo" href="#accueil">CM.</a>

    <nav aria-label="Navigation principale">
      <ul>
        <li><a href="#accueil">Accueil</a></li>
        <li><a href="#apropos">À propos</a></li>
        <li><a href="#competences">Compétences</a></li>
        <li><a href="#projets">Projets</a></li>
        <li><a href="#galerie">Galerie</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>

    <button class="control" id="themeBtn" type="button"
      aria-label="Changer le thème">🌙</button>
  </div>
</header>

<main>

  <!-- ACCUEIL -->
  <section class="hero" id="accueil">
    <div class="container hero-inner">

      <div class="photo-ring">
        <img src="34.jpeg"
             alt="Photo professionnelle de Maissa"
             onerror="this.src='35.jpeg'">
      </div>

      <span class="eyebrow">Portfolio personnel · 2026</span>

      <h1>
        Bonjour, je suis
        <span class="gradient">Charfi Maissa</span>
      </h1>

      <p>
        Étudiante en E-Business à l’ESSECT, passionnée par le marketing
        digital, le développement web et le commerce électronique.
        J’aime transformer les idées en expériences digitales utiles
        et créatives.
      </p>

      <div class="actions">
        <a class="btn btn-primary" href="#projets">
          Découvrir mes projets
        </a>

        <a class="btn btn-outline"
           href="https://www.linkedin.com/in/charfi-maissa-600764440?trk=contact-info"
           target="_blank" rel="noopener noreferrer">
          Mon LinkedIn ↗
        </a>
      </div>

    </div>
  </section>

  <!-- À PROPOS -->
  <section id="apropos">
    <div class="container">

      <h2>À propos de <span class="gradient">moi</span></h2>

      <p class="section-intro">
        Un profil qui associe créativité, compétences numériques
        et sens du commerce.
      </p>

      <div class="card">
        <p>
          Je suis étudiante en Licence E-Business à l’École Supérieure
          des Sciences Économiques et Commerciales de Tunis (ESSECT).
          À travers mes projets universitaires et mes expériences,
          je développe mes compétences en création de sites web,
          e-commerce, référencement naturel (SEO) et communication digitale.
          Curieuse, motivée et créative, je souhaite continuer à apprendre
          et contribuer à des projets numériques concrets.
        </p>

        <div class="tag-list">
          <span class="tag">E-Business</span>
          <span class="tag">Marketing digital</span>
          <span class="tag">E-commerce</span>
          <span class="tag">Développement web</span>
          <span class="tag">SEO</span>
        </div>
      </div>

    </div>
  </section>

  <!-- COMPÉTENCES -->
  <section id="competences">
    <div class="container">

      <h2>Mes <span class="gradient">compétences</span></h2>

      <p class="section-intro">
        Des compétences orientées vers les projets digitaux
        et les besoins des entreprises.
      </p>

      <div class="grid">

        <article class="card">
          <h3>Marketing digital</h3>
          <ul>
            <li>Marketing sur les réseaux sociaux</li>
            <li>Création de contenu</li>
            <li>SEO et visibilité en ligne</li>
            <li>Stratégie digitale</li>
          </ul>
        </article>

        <article class="card">
          <h3>Développement web</h3>
          <ul>
            <li>Structure HTML et mise en page CSS</li>
            <li>Bases de JavaScript</li>
            <li>Conception de sites web</li>
            <li>Amélioration de l’expérience utilisateur</li>
          </ul>
        </article>

        <article class="card">
          <h3>E-commerce & outils</h3>
          <ul>
            <li>Stratégie commerciale en ligne</li>
            <li>Canva et création visuelle</li>
            <li>Power BI</li>
            <li>Travail d’équipe et adaptabilité</li>
          </ul>
        </article>

      </div>
    </div>
  </section>

  <!-- PROJETS -->
  <section id="projets">
    <div class="container">

      <h2>Mes <span class="gradient">projets</span></h2>

      <p class="section-intro">
        Quelques exemples de domaines explorés dans mes travaux
        universitaires et projets web.
      </p>

      <div class="grid-2">

        <article class="card project-card">
          <h3>Site web e-commerce</h3>
          <p>
            Conception d’un site de vente en ligne avec une présentation
            claire des produits et un parcours utilisateur pensé pour
            faciliter la navigation.
          </p>
          <div class="tag-list">
            <span class="tag">E-commerce</span>
            <span class="tag">Web</span>
          </div>
        </article>

        <article class="card project-card">
          <h3>Site de gestion de commandes</h3>
          <p>
            Projet de site web destiné à organiser les articles
            et à simplifier la consultation ou le passage des commandes.
          </p>
          <div class="tag-list">
            <span class="tag">Organisation</span>
            <span class="tag">UX</span>
          </div>
        </article>

        <article class="card project-card">
          <h3>Projet marketing digital</h3>
          <p>
            Travaux universitaires autour du SEO, de la création
            de contenu et de la présence digitale d’une marque.
          </p>
          <div class="tag-list">
            <span class="tag">SEO</span>
            <span class="tag">Contenu</span>
          </div>
        </article>

        <article class="card project-card">
          <h3>Portfolio personnel</h3>
          <p>
            Création de cette vitrine pour présenter mon parcours,
            mes compétences et mes projets dans un style nude,
            moderne et professionnel.
          </p>
          <div class="tag-list">
            <span class="tag">HTML</span>
            <span class="tag">CSS</span>
            <span class="tag">Responsive</span>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- GALERIE -->
  <section id="galerie">
    <div class="container">

      <h2>Ma <span class="gradient">galerie</span></h2>

      <p class="section-intro">
        Des images illustrant des situations professionnelles
        et universitaires.
      </p>

      <div class="gallery">

        <figure>
          <img src="33.jpeg"
               alt="Maissa dans un cadre professionnel"
               loading="lazy">
               <img src="35.jpeg"
               alt="Maissa dans un cadre professionnel"
               loading="lazy">
          <figcaption>
            Échange dans un environnement professionnel
          </figcaption>
        </figure>

        <figure>
          <img src="32.jpeg"
               alt="Maissa en cours à l'université avec son ordinateur"
               loading="lazy">
                <img src="39.jpeg"
               alt="Maissa en cours à l'université avec son ordinateur"
               loading="lazy">
          <figcaption>
            Apprentissage et vie universitaire
          </figcaption>
        </figure>

      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">

      <h2>Restons en <span class="gradient">contact</span></h2>

      <div class="card contact-card">
        <p>
          Pour découvrir mon parcours ou échanger autour d’un projet,
          vous pouvez me retrouver sur LinkedIn ou m’écrire par e-mail.
        </p>

        <div class="actions">
          <a class="btn btn-primary"
             href="https://www.linkedin.com/in/charfi-maissa-600764440?trk=contact-info"
             target="_blank" rel="noopener noreferrer">
            Visiter mon LinkedIn ↗
          </a>

          <a class="btn btn-outline"
             href="mailto:charfimaissa@gmail.com">
            charfimaissa@gmail.com
          </a>
        </div>
      </div>

    </div>
  </section>

</main>

<footer>
  © <span id="year"></span> Charfi Maissa · Portfolio E-Business
</footer>

<script>
  // Gestion du mode clair / sombre
  const themeBtn = document.getElementById('themeBtn');

  const savedTheme = localStorage.getItem('maissa-portfolio-theme');

  if (savedTheme) {
    document.documentElement.setAttribute('data-theme', savedTheme);
  }

  function updateThemeIcon() {
    const darkMode =
      document.documentElement.getAttribute('data-theme') === 'dark';

    themeBtn.textContent = darkMode ? '☀️' : '🌙';
  }

  updateThemeIcon();

  themeBtn.addEventListener('click', () => {
    const currentTheme =
      document.documentElement.getAttribute('data-theme');

    const nextTheme = currentTheme === 'dark' ? 'light' : 'dark';

    document.documentElement.setAttribute('data-theme', nextTheme);

    localStorage.setItem('maissa-portfolio-theme', nextTheme);

    updateThemeIcon();
  });

  // Année automatique dans le pied de page
  document.getElementById('year').textContent =
    new Date().getFullYear();
</script>

</body>
</html>
