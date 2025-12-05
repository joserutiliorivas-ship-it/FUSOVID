# FUSOVID
Fundación Social Vida Digna 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Fundación Social Vida Digna - FUSOVID</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="Fundación Social Vida Digna - FUSOVID. Organización social sin ánimo de lucro que contribuye al desarrollo humano integral y a la paz con justicia social, con enfoque étnico, territorial y de género." />

  <style>
    :root {
      /* Ajusta estos colores según tu logo cuando me lo envíes */
      --color-primario: #005f73;
      --color-secundario: #0a9396;
      --color-acento: #ee9b00;
      --color-fondo: #f5f5f5;
      --color-texto: #253238;
      --color-blanco: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--color-fondo);
      color: var(--color-texto);
      line-height: 1.6;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    img {
      max-width: 100%;
      display: block;
    }

    /* HEADER / NAV */

    header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      background: rgba(255, 255, 255, 0.96);
      box-shadow: 0 2px 6px rgba(0,0,0,0.08);
      z-index: 999;
      backdrop-filter: blur(10px);
    }

    .nav-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0.6rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 0.6rem;
    }

    .logo img {
      height: 42px; /* aquí irá tu logo */
      width: auto;
    }

    .logo-text {
      display: flex;
      flex-direction: column;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .logo-text strong {
      font-size: 0.9rem;
      color: var(--color-primario);
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.2rem;
      font-size: 0.95rem;
    }

    nav li a {
      padding: 0.3rem 0.6rem;
      border-radius: 999px;
      transition: background 0.2s;
    }

    nav li a:hover {
      background: rgba(0,95,115,0.08);
    }

    .btn-primario-nav {
      background: var(--color-primario);
      color: var(--color-blanco) !important;
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 600;
    }

    .btn-primario-nav:hover {
      background: var(--color-secundario);
    }

    /* Botón menú móvil */

    .nav-toggle {
      display: none;
      font-size: 1.4rem;
      background: none;
      border: none;
      cursor: pointer;
    }

    /* HERO */

    .hero {
      margin-top: 70px; /* altura del header fijo */
      background: radial-gradient(circle at top left, #0a9396 0, #005f73 40%, #001219 100%);
      color: var(--color-blanco);
      padding: 4rem 1.25rem 4rem;
    }

    .hero-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 2.5rem;
      align-items: center;
    }

    .hero h1 {
      font-size: clamp(2rem, 3vw, 2.7rem);
      margin-bottom: 1rem;
    }

    .hero-highlight {
      color: var(--color-acento);
      font-weight: 700;
    }

    .hero p {
      margin-bottom: 1.5rem;
      max-width: 32rem;
      font-size: 1rem;
      opacity: 0.95;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-bottom: 1rem;
    }

    .btn-primario,
    .btn-secundario {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.75rem 1.3rem;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-size: 0.95rem;
      font-weight: 600;
      transition: transform 0.15s ease, box-shadow 0.15s ease, background 0.15s;
    }

    .btn-primario {
      background: var(--color-acento);
      color: #1a1a1a;
      box-shadow: 0 10px 18px rgba(0,0,0,0.25);
    }

    .btn-primario:hover {
      transform: translateY(-1px);
      box-shadow: 0 14px 24px rgba(0,0,0,0.35);
      background: #ffb703;
    }

    .btn-secundario {
      background: transparent;
      color: var(--color-blanco);
      border: 1px solid rgba(255,255,255,0.7);
    }

    .btn-secundario:hover {
      background: rgba(255,255,255,0.08);
    }

    .hero-meta {
      font-size: 0.82rem;
      opacity: 0.85;
    }

    .hero-card {
      background: rgba(255,255,255,0.06);
      border-radius: 18px;
      padding: 1.5rem;
      border: 1px solid rgba(255,255,255,0.15);
      backdrop-filter: blur(4px);
      box-shadow: 0 16px 30px rgba(0,0,0,0.25);
    }

    .hero-card h2 {
      font-size: 1.1rem;
      margin-bottom: 0.8rem;
    }

    .hero-taglist {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-top: 0.6rem;
      margin-bottom: 0.8rem;
    }

    .hero-tag {
      font-size: 0.78rem;
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.35);
      opacity: 0.9;
    }

    .hero-stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0,1fr));
      gap: 0.8rem;
      margin-top: 0.6rem;
    }

    .hero-stat {
      font-size: 0.8rem;
      background: rgba(0,0,0,0.25);
      padding: 0.6rem 0.7rem;
      border-radius: 12px;
    }

    .hero-stat strong {
      display: block;
      font-size: 1rem;
      margin-bottom: 0.2rem;
    }

    /* SECCIONES GENERALES */

    section {
      padding: 3rem 1.25rem;
    }

    .section-inner {
      max-width: 1200px;
      margin: 0 auto;
    }

    .section-header {
      text-align: center;
      margin-bottom: 2rem;
    }

    .section-header h2 {
      font-size: 1.6rem;
      margin-bottom: 0.4rem;
      color: var(--color-primario);
    }

    .section-header p {
      font-size: 0.95rem;
      opacity: 0.85;
      max-width: 40rem;
      margin: 0 auto;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      background: rgba(0,95,115,0.07);
      color: var(--color-primario);
      padding: 0.3rem 0.6rem;
      border-radius: 999px;
      margin-bottom: 0.7rem;
    }

    /* QUIÉNES SOMOS */

    .about-grid {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 2rem;
      align-items: center;
    }

    .about-text p {
      margin-bottom: 0.7rem;
      font-size: 0.95rem;
    }

    .about-highlights {
      display: grid;
      grid-template-columns: repeat(2, minmax(0,1fr));
      gap: 0.8rem;
      margin-top: 1rem;
    }

    .about-card {
      background: var(--color-blanco);
      padding: 0.9rem;
      border-radius: 14px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.06);
      font-size: 0.9rem;
    }

    .about-card strong {
      display: block;
      margin-bottom: 0.25rem;
      color: var(--color-primario);
    }

    .about-image {
      background: linear-gradient(135deg, #e0fbfc, #cde8ff);
      border-radius: 18px;
      padding: 1.2rem;
      display: grid;
      place-items: center;
      min-height: 220px;
      text-align: center;
      font-size: 0.9rem;
      color: #123;
    }

    /* OBJETIVO GENERAL / OBJETIVOS / LÍNEAS */

    .mv-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0,1fr));
      gap: 1rem;
    }

    .mv-card {
      background: var(--color-blanco);
      padding: 1.2rem;
      border-radius: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      font-size: 0.9rem;
    }

    .mv-card h3 {
      font-size: 1rem;
      margin-bottom: 0.4rem;
      color: var(--color-primario);
    }

    .mv-card ul {
      padding-left: 1.2rem;
      font-size: 0.9rem;
    }

    .mv-card ul li {
      margin-bottom: 0.35rem;
    }

    /* LÍNEAS ESTRATÉGICAS / PROGRAMAS */

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0,1fr));
      gap: 1rem;
    }

    .card {
      background: var(--color-blanco);
      padding: 1.1rem;
      border-radius: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      font-size: 0.9rem;
    }

    .card h3 {
      font-size: 1rem;
      margin-bottom: 0.3rem;
      color: var(--color-primario);
    }

    .tag {
      display: inline-block;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      padding: 0.2rem 0.5rem;
      border-radius: 999px;
      background: rgba(0,95,115,0.06);
      color: var(--color-primario);
      margin-bottom: 0.5rem;
    }

    /* PROYECTOS DESTACADOS */

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0,1fr));
      gap: 1rem;
    }

    .project-card {
      background: var(--color-blanco);
      padding: 1rem;
      border-radius: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      font-size: 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .project-meta {
      font-size: 0.78rem;
      opacity: 0.8;
    }

    /* TESTIMONIOS E IMPACTO */

    .impact-grid {
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    .stats-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      margin-top: 0.8rem;
    }

    .stat-pill {
      background: var(--color-blanco);
      padding: 0.7rem 0.9rem;
      border-radius: 999px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
      font-size: 0.8rem;
    }

    .stat-pill strong {
      margin-right: 0.2rem;
    }

    .testimonials {
      display: grid;
      gap: 0.8rem;
    }

    .testimonial {
      background: var(--color-blanco);
      padding: 0.9rem;
      border-radius: 14px;
      font-size: 0.85rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    }

    .testimonial strong {
      display: block;
      margin-top: 0.4rem;
      font-size: 0.8rem;
      color: var(--color-primario);
    }

    /* ALIADOS */

    .allies-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      justify-content: center;
      font-size: 0.85rem;
    }

    .ally-pill {
      background: var(--color-blanco);
      padding: 0.4rem 0.8rem;
      border-radius: 999px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    }

    /* BLOG / NOTICIAS */

    .blog-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0,1fr));
      gap: 1rem;
    }

    .blog-card {
      background: var(--color-blanco);
      padding: 1rem;
      border-radius: 14px;
      font-size: 0.85rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }

    .blog-card h3 {
      font-size: 0.98rem;
      margin-bottom: 0.35rem;
      color: var(--color-primario);
    }

    .blog-card small {
      display: block;
      margin-bottom: 0.3rem;
      opacity: 0.7;
    }

    .blog-card a.read-more {
      font-size: 0.8rem;
      color: var(--color-secundario);
      font-weight: 600;
    }

    /* HAZ TU APORTE */

    .cta-section {
      background: linear-gradient(135deg, #0a9396, #005f73);
      color: var(--color-blanco);
      text-align: center;
      padding: 3rem 1.25rem;
    }

    .cta-section h2 {
      font-size: 1.7rem;
      margin-bottom: 0.7rem;
    }

    .cta-section p {
      max-width: 32rem;
      margin: 0 auto 1.2rem;
      font-size: 0.95rem;
      opacity: 0.95;
    }

    .cta-buttons {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 0.8rem;
      margin-top: 0.7rem;
    }

    .btn-light {
      background: var(--color-blanco);
      color: #1a1a1a;
      padding: 0.75rem 1.3rem;
      border-radius: 999px;
      font-size: 0.95rem;
      font-weight: 600;
      border: none;
      cursor: pointer;
      box-shadow: 0 10px 18px rgba(0,0,0,0.25);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .btn-light:hover {
      transform: translateY(-1px);
      box-shadow: 0 14px 24px rgba(0,0,0,0.35);
    }

    .btn-outline-light {
      background: transparent;
      color: var(--color-blanco);
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.85);
      padding: 0.7rem 1.2rem;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .btn-outline-light:hover {
      background: rgba(255,255,255,0.08);
    }

    /* CONTACTO */

    #contacto {
      background: #ffffff;
    }

    .contact-grid {
      display: grid;
      grid-template-columns: 1.1fr 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    form {
      display: grid;
      gap: 0.9rem;
    }

    label {
      font-size: 0.85rem;
      font-weight: 600;
    }

    input,
    textarea,
    select {
      width: 100%;
      padding: 0.6rem 0.7rem;
      border-radius: 10px;
      border: 1px solid #d0d7dd;
      font-size: 0.9rem;
      font-family: inherit;
      resize: vertical;
      min-height: 42px;
    }

    textarea {
      min-height: 120px;
    }

    .contact-info {
      font-size: 0.9rem;
      background: var(--color-fondo);
      padding: 1rem;
      border-radius: 14px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
    }

    .contact-info p {
      margin-bottom: 0.6rem;
    }

    .contact-info strong {
      color: var(--color-primario);
    }

    /* FOOTER */

    footer {
      background: #001219;
      color: rgba(255,255,255,0.85);
      padding: 1.5rem 1.25rem;
      font-size: 0.8rem;
    }

    .footer-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 0.6rem;
      align-items: center;
    }

    .footer-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
    }

    .footer-links a {
      opacity: 0.9;
    }

    .footer-links a:hover {
      opacity: 1;
      text-decoration: underline;
    }

    /* RESPONSIVE */

    @media (max-width: 900px) {
      .hero-inner,
      .about-grid,
      .impact-grid,
      .contact-grid,
      .projects-grid {
        grid-template-columns: 1fr;
      }

      .hero {
        padding-top: 3.5rem;
      }

      .hero-card {
        order: -1;
      }

      nav ul {
        position: absolute;
        top: 100%;
        right: 1.25rem;
        background: #ffffff;
        flex-direction: column;
        padding: 0.8rem;
        border-radius: 10px;
        box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        display: none;
      }

      nav ul.show {
        display: flex;
      }

      .nav-toggle {
        display: block;
      }
    }

    @media (max-width: 720px) {
      .mv-grid,
      .grid-3,
      .blog-grid {
        grid-template-columns: 1fr;
      }

      .about-highlights {
        grid-template-columns: 1fr;
      }

      .hero-actions {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="nav-container">
      <div class="logo">
        <!-- Sustituye 'logo-fusovid.png' por el nombre real de tu archivo de logo -->
        <img src="logo-fusovid.png" alt="Logo Fundación Social Vida Digna - FUSOVID" />
        <div class="logo-text">
          <strong>FUSOVID</strong>
          <span>Fundación Social Vida Digna</span>
        </div>
      </div>
      <nav>
        <button class="nav-toggle" aria-label="Abrir menú">☰</button>
        <ul id="nav-menu">
          <li><a href="#inicio">Inicio</a></li>
          <li><a href="#quienes-somos">Quiénes somos</a></li>
          <li><a href="#objetivos">Objetivos</a></li>
          <li><a href="#programas">Líneas y Programas</a></li>
          <li><a href="#proyectos">Proyectos</a></li>
          <li><a href="#aporta">Haz tu aporte</a></li>
          <li><a href="#contacto" class="btn-primario-nav">Contacto</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="inicio">
    <div class="hero-inner">
      <div>
        <h1>
          Construimos <span class="hero-highlight">vida digna</span> y
          paz con justicia social en los territorios.
        </h1>
        <p>
          La Fundación Social Vida Digna – FUSOVID es una ONG de comunidades negras,
          raizales y palenqueras, autónoma e independiente, que impulsa procesos de
          desarrollo humano integral y protección de derechos en contextos de pobreza,
          exclusión y conflicto armado.
        </p>
        <div class="hero-actions">
          <a href="#aporta" class="btn-primario">Quiero apoyar</a>
          <a href="#quienes-somos" class="btn-secundario">Conoce nuestro trabajo</a>
        </div>
        <div class="hero-meta">
          Trabajamos con niños, niñas, adolescentes, jóvenes, mujeres, comunidades
          étnicas, campesinas y personas en movilidad humana, con enfoque diferencial y territorial.
        </div>
      </div>
      <div class="hero-card">
        <h2>Impacto en territorio</h2>
        <p>
          Acompañamos comunidades para fortalecer sus capacidades, exigir derechos,
          promover proyectos productivos y tejer paz desde la base, de manera participativa y organizada.
        </p>
        <div class="hero-taglist">
          <span class="hero-tag">Desarrollo humano</span>
          <span class="hero-tag">Derechos humanos</span>
          <span class="hero-tag">Paz territorial</span>
        </div>
        <div class="hero-stat-grid">
          <div class="hero-stat">
            <strong>+XX</strong>
            Comunidades acompañadas
          </div>
          <div class="hero-stat">
            <strong>+XXX</strong>
            Personas beneficiarias
          </div>
          <div class="hero-stat">
            <strong>+X años</strong>
            Experiencia organizativa
          </div>
          <div class="hero-stat">
            <strong>+XX</strong>
            Alianzas y convenios
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- QUIÉNES SOMOS -->
  <section id="quienes-somos">
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Quiénes somos</span>
        <h2>Fundación Social Vida Digna – FUSOVID</h2>
        <p>
          Somos una organización sin ánimo de lucro, de derecho privado, con domicilio principal
          en Istmina, Chocó, y presencia potencial en todo el territorio nacional y en el exterior. 0
        </p>
      </div>

      <div class="about-grid">
        <div class="about-text">
          <p>
            FUSOVID se constituye como una ONG de comunidades negras, raizales y palenqueras,
            de carácter permanente, independiente y autónomo, orientada al beneficio común y a la
            defensa de la dignidad humana. 1
          </p>
          <p>
            Desde nuestra identidad étnica y territorial, promovemos procesos de organización
            social, acompañamiento psicosocial y jurídico, iniciativas productivas y acciones de
            incidencia para transformar realidades de pobreza, exclusión y violencia.
          </p>

          <div class="about-highlights">
            <div class="about-card">
              <strong>Enfoque diferencial</strong>
              Trabajamos con enfoque étnico, territorial, de género y generacional, reconociendo
              las particularidades de cada comunidad y sus saberes.
            </div>
            <div class="about-card">
              <strong>Gestión de proyectos</strong>
              Diseñamos, formulamos y ejecutamos proyectos sociales, comunitarios, productivos,
              educativos, culturales y ambientales, en alianza con múltiples actores. 2
            </div>
          </div>
        </div>

        <div class="about-image">
          <p>
            Aquí puedes ubicar una fotografía institucional o collage:
            <br /><strong>territorio, comunidades organizadas, procesos productivos y acciones de paz.</strong>
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- OBJETIVO GENERAL, OBJETIVOS ESPECÍFICOS Y LÍNEAS ESTRATÉGICAS -->
  <section id="objetivos">
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Marco institucional</span>
        <h2>Objetivo general, objetivos específicos y líneas estratégicas</h2>
        <p>
          Esta sección recoge la esencia del objeto social de FUSOVID tal como está definido
          en sus estatutos reformados.
        </p>
      </div>

      <div class="mv-grid">
        <!-- OBJETIVO GENERAL -->
        <div class="mv-card">
          <h3>Objetivo general</h3>
          <p>
            Contribuir al desarrollo humano integral y a la construcción de paz con justicia social
            en el territorio nacional, a través de programas, proyectos y servicios que fortalezcan
            capacidades individuales y colectivas, garanticen derechos y mejoren las condiciones de
            vida de comunidades en pobreza, exclusión o vulnerabilidad. 3
          </p>
        </div>

        <!-- OBJETIVOS ESPECÍFICOS -->
        <div class="mv-card">
          <h3>Objetivos específicos</h3>
          <ul>
            <li>
              Implementar programas y proyectos sociales, comunitarios y productivos que aporten a la
              calidad de vida de comunidades vulnerables.
            </li>
            <li>
              Fortalecer capacidades individuales, familiares, organizativas y comunitarias mediante
              formación, liderazgo y participación ciudadana.
            </li>
            <li>
              Promover la garantía y exigibilidad de derechos humanos y colectivos, con énfasis en
              poblaciones étnicas, mujeres, NNAJ y víctimas del conflicto armado.
            </li>
            <li>
              Impulsar iniciativas de desarrollo sostenible, seguridad alimentaria y protección
              ambiental, incluyendo unidades productivas agropecuarias, acuícolas, pesqueras y
              agroturísticas. 4
            </li>
            <li>
              Acompañar procesos de atención psicosocial, jurídica y humanitaria para personas y comunidades
              en alta vulnerabilidad o movilidad humana.
            </li>
            <li>
              Fomentar la cultura, el arte, el deporte y la memoria histórica como herramientas de
              construcción de paz y cohesión social.
            </li>
            <li>
              Incidir en políticas públicas locales, regionales y nacionales en temas de desarrollo humano,
              justicia social y paz territorial.
            </li>
            <li>
              Establecer alianzas estratégicas con entidades públicas, privadas, cooperación internacional
              y sociedad civil para potenciar el impacto de la Fundación.
            </li>
          </ul>
        </div>

        <!-- LÍNEAS ESTRATÉGICAS -->
        <div class="mv-card">
          <h3>Líneas estratégicas</h3>
          <p>
            FUSOVID orienta su acción institucional a través de cuatro grandes líneas estratégicas: 5
          </p>
          <ul>
            <li>Cuidado de la vida en todas sus dimensiones.</li>
            <li>Protección, conservación y aprovechamiento responsable del ambiente.</li>
            <li>Emprendimiento e innovación social y productiva.</li>
            <li>Producción, transformación y comercialización con enfoque solidario y asociativo.</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- LÍNEAS DE TRABAJO / PROGRAMAS -->
  <section id="programas">
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Líneas y programas</span>
        <h2>Áreas de trabajo prioritarias</h2>
        <p>
          A partir del objeto social y de las actividades definidas en los estatutos, FUSOVID
          despliega su acción en varias áreas programáticas articuladas.
        </p>
      </div>

      <div class="grid-3">
        <div class="card">
          <span class="tag">NNAJ y familias</span>
          <h3>Protección integral de niñas, niños, adolescentes y jóvenes</h3>
          <p>
            Programas de atención y restablecimiento de derechos, hogares de paso, centros de
            protección y acompañamiento psicosocial y familiar, con enfoque diferencial y restaurativo. 6
          </p>
        </div>
        <div class="card">
          <span class="tag">Étnico y rural</span>
          <h3>Comunidades étnicas y rurales</h3>
          <p>
            Acompañamiento a consejos comunitarios, cabildos y resguardos en planes de vida,
            desarrollo territorial, consulta previa, defensa de derechos étnicos y fortalecimiento
            del movimiento campesino. 7
          </p>
        </div>
        <div class="card">
          <span class="tag">Economía digna</span>
          <h3>Desarrollo productivo y seguridad alimentaria</h3>
          <p>
            Proyectos agroecológicos, acuícolas, pesqueros y agroturísticos; apoyo a cadenas
            productivas, compra y comercialización de pequeños productores y promoción de
            economías solidarias y circulares. 8
          </p>
        </div>
      </div>

      <div class="grid-3" style="margin-top:1rem;">
        <div class="card">
          <span class="tag">Formación</span>
          <h3>Escuelas y procesos formativos</h3>
          <p>
            Escuelas de liderazgo, talleres en derechos humanos, paz, género, salud mental,
            cuidado del ambiente y formación técnica y profesional para potenciar capacidades locales. 9
          </p>
        </div>
        <div class="card">
          <span class="tag">Atención integral</span>
          <h3>Atención psicosocial, jurídica y humanitaria</h3>
          <p>
            Acompañamiento a víctimas del conflicto armado, desplazados y población migrante;
            orientación jurídica, intervención en crisis y fortalecimiento de la resiliencia comunitaria. 10
          </p>
        </div>
        <div class="card">
          <span class="tag">Cultura y deporte</span>
          <h3>Arte, cultura y deporte para la paz</h3>
          <p>
            Escuelas artísticas y deportivas, eventos comunitarios de memoria histórica, diálogos
            intergeneracionales y actividades que fortalecen identidad cultural y tejido social. 11
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- PROYECTOS DESTACADOS -->
  <section id="proyectos">
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Proyectos</span>
        <h2>Iniciativas y procesos en marcha</h2>
        <p>
          Aquí puedes ir cargando, uno a uno, los proyectos que vayas formulando y ejecutando
          desde FUSOVID en distintos municipios y regiones.
        </p>
      </div>

      <div class="projects-grid">
        <div class="project-card">
          <span class="tag">Proyecto social</span>
          <h3>Fortalecimiento comunitario y protección de NNAJ</h3>
          <p class="project-meta">Municipio / Territorio – Año</p>
          <p>
            Proceso de acompañamiento integral a familias, niñas, niños, adolescentes y jóvenes
            en contextos de conflicto armado, con acciones educativas, psicosociales y de organización comunitaria.
          </p>
        </div>

        <div class="project-card">
          <span class="tag">Proyecto productivo</span>
          <h3>Unidades agroecológicas y economía solidaria</h3>
          <p class="project-meta">Municipio / Territorio – Año</p>
          <p>
            Establecimiento y fortalecimiento de unidades productivas campesinas y étnicas,
            articuladas a cadenas de valor asociativas, para garantizar ingresos dignos y soberanía alimentaria.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- IMPACTO Y TESTIMONIOS -->
  <section>
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Impacto</span>
        <h2>Historias de vida y transformación</h2>
        <p>
          Más que indicadores, nos importan las personas y las historias de cambio que se van
          tejiendo en cada comunidad acompañada.
        </p>
      </div>

      <div class="impact-grid">
        <div>
          <p>
            A través de la combinación entre acompañamiento social, formación, proyectos productivos
            e incidencia política, la Fundación aporta a la reconstrucción del tejido social, la defensa
            de los derechos y la consolidación de territorios de paz.
          </p>
          <div class="stats-row">
            <div class="stat-pill"><strong>+XXX</strong> personas acompañadas</div>
            <div class="stat-pill"><strong>+XX</strong> iniciativas productivas</div>
            <div class="stat-pill"><strong>+XX</strong> procesos de liderazgo comunitario</div>
          </div>
        </div>

        <div class="testimonials">
          <div class="testimonial">
            “Con la Fundación aprendimos a organizarnos, a reclamar nuestros derechos y a
            construir soluciones colectivas para nuestras familias.”
            <strong>Lideresa comunitaria</strong>
          </div>
          <div class="testimonial">
            “Los procesos con NNAJ nos ayudaron a sanar, a soñar y a ver nuestro territorio
            como un lugar posible para vivir con dignidad.”
            <strong>Joven participante</strong>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ALIADOS -->
  <section>
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Alianzas</span>
        <h2>Redes y aliados estratégicos</h2>
        <p>
          Las alianzas con entidades públicas, privadas, organizaciones sociales y cooperación
          internacional son clave para ampliar el alcance de nuestras acciones. 12
        </p>
      </div>

      <div class="allies-row">
        <div class="ally-pill">Organizaciones comunitarias</div>
        <div class="ally-pill">Consejos comunitarios y cabildos</div>
        <div class="ally-pill">Entidades públicas locales y nacionales</div>
        <div class="ally-pill">Cooperación internacional</div>
        <div class="ally-pill">Universidades y centros de investigación</div>
        <div class="ally-pill">Sectores productivos solidarios</div>
      </div>
    </div>
  </section>

  <!-- BLOG / NOTICIAS -->
  <section>
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Actualidad</span>
        <h2>Noticias, comunicados y reflexiones</h2>
        <p>
          Este espacio está pensado para publicar avances de proyectos, comunicados,
          materiales pedagógicos e información relevante para las comunidades aliadas.
        </p>
      </div>

      <div class="blog-grid">
        <article class="blog-card">
          <small>Fecha</small>
          <h3>Título de noticia o comunicado</h3>
          <p>
            Breve resumen de la noticia o comunicado para invitar a las personas a hacer clic
            y conocer el contenido completo.
          </p>
          <a href="#" class="read-more">Leer más →</a>
        </article>
        <article class="blog-card">
          <small>Fecha</small>
          <h3>Crónica de un proceso comunitario</h3>
          <p>
            Relato de una experiencia significativa en territorio que muestre el impacto
            del trabajo desarrollado por la Fundación y sus aliados.
          </p>
          <a href="#" class="read-more">Leer más →</a>
        </article>
        <article class="blog-card">
          <small>Fecha</small>
          <h3>Material pedagógico o reflexión</h3>
          <p>
            Texto sobre dignidad humana, justicia social, espiritualidad liberadora,
            memoria histórica o paz territorial, disponible para descarga.
          </p>
          <a href="#" class="read-more">Leer más →</a>
        </article>
      </div>
    </div>
  </section>

  <!-- HAZ TU APORTE -->
  <section id="aporta" class="cta-section">
    <div class="section-inner">
      <h2>Haz parte de la construcción de vida digna</h2>
      <p>
        Tu apoyo permite que FUSOVID continúe acompañando procesos de transformación en territorios
        históricamente excluidos. Puedes vincularte como voluntario, aliado o donante.
      </p>
      <div class="cta-buttons">
        <button class="btn-light" onclick="document.getElementById('contacto').scrollIntoView({behavior:'smooth'})">
          Quiero ser voluntario
        </button>
        <button class="btn-outline-light">
          Información para donaciones
        </button>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto">
    <div class="section-inner">
      <div class="section-header">
        <span class="pill">Contacto</span>
        <h2>Conversemos</h2>
        <p>
          Déjanos tu mensaje si deseas más información, proponer una alianza o vincularte
          a los procesos de la Fundación Social Vida Digna – FUSOVID.
        </p>
      </div>

      <div class="contact-grid">
        <form>
          <div>
            <label for="nombre">Nombre completo</label>
            <input type="text" id="nombre" name="nombre" placeholder="Tu nombre" required />
          </div>
          <div>
            <label for="email">Correo electrónico</label>
            <input type="email" id="email" name="email" placeholder="tunombre@correo.com" required />
          </div>
          <div>
            <label for="tipo">Motivo del contacto</label>
            <select id="tipo" name="tipo">
              <option>Quiero apoyar como voluntario</option>
              <option>Interés en donaciones</option>
              <option>Propuesta de alianza</option>
              <option>Otra consulta</option>
            </select>
          </div>
          <div>
            <label for="mensaje">Mensaje</label>
            <textarea id="mensaje" name="mensaje" placeholder="Cuéntanos cómo te gustaría aportar o en qué podemos ayudarte."></textarea>
          </div>
          <div>
            <button type="submit" class="btn-primario">Enviar mensaje</button>
          </div>
        </form>

        <div class="contact-info">
          <p>
            <strong>Fundación Social Vida Digna – FUSOVID</strong><br />
            Santa Genoveva, Edificio Oliver, Apto 401<br />
            Istmina – Chocó, Colombia 13
          </p>
          <p>
            <strong>Correo principal:</strong> fusovid@gmail.com<br />
            <strong>Correo alterno:</strong> joserutiliorivas@gmail.com
          </p>
          <p>
            Aquí puedes añadir teléfono fijo y/o WhatsApp institucional, cuando lo definas.
          </p>
          <p>
            También puedes incluir íconos y enlaces a redes sociales oficiales (Facebook, Instagram, YouTube, etc.).
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-inner">
      <div>© <span id="year"></span> Fundación Social Vida Digna – FUSOVID. Todos los derechos reservados.</div>
      <div class="footer-links">
        <a href="#inicio">Inicio</a>
        <a href="#quienes-somos">Quiénes somos</a>
        <a href="#programas">Líneas y Programas</a>
        <a href="#contacto">Contacto</a>
      </div>
    </div>
  </footer>

  <script>
    // Año dinámico en el footer
    document.getElementById("year").textContent = new Date().getFullYear();

    // Menú móvil
    const navToggle = document.querySelector(".nav-toggle");
    const navMenu = document.getElementById("nav-menu");

    navToggle.addEventListener("click", () => {
      navMenu.classList.toggle("show");
    });

    // Scroll suave para enlaces internos
    document.querySelectorAll('a[href^="#"]').forEach(ancla => {
      ancla.addEventListener("click", function (e) {
        const destino = document.querySelector(this.getAttribute("href"));
        if (destino) {
          e.preventDefault();
          destino.scrollIntoView({ behavior: "smooth" });
          navMenu.classList.remove("show");
        }
      });
    });
  </script>
</body>
</html>
