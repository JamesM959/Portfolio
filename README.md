<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>James Miller – Portfolio</title>
  <meta name="claude:search" content="A single-page personal portfolio for an Immersive Software Engineering student. It has an intro, an ISE section, selected projects, events, education, a toolkit list and contact links. Plain text layout with no background colour or artwork.">
  <style>
  :root {
    --bg: #dbeafe;
    --fg: #111;
    --mute: #666;
    --line: #ddd;
    --note-bg: #fff4a8;
    --note-fg: #332d00;
    box-sizing: border-box;
    padding-top: env(safe-area-inset-top, 0px);
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }

  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #111;
      --fg: #eee;
      --mute: #999;
      --line: #333;
      --note-bg: #665f22;
      --note-fg: #fffbd0;
    }
  }

  :root[data-theme="dark"] {
    --bg: #111;
    --fg: #eee;
    --mute: #999;
    --line: #333;
  }

  html {
    scroll-padding-top: env(safe-area-inset-top, 0px);
  }

  * {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    background: var(--bg);
    color: var(--fg);
    font: 16px/1.6 ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  }

  a {
    color: inherit;
  }

  main {
    max-width: 860px;
    margin: 0 auto;
    padding: 0 20px 60px;
  }

  .intro-layout {
    display: grid;
    grid-template-columns: minmax(0, 1.1fr) minmax(280px, 0.9fr);
    gap: 42px;
    align-items: center;
  }

  .career-box {
    position: relative;
    align-self: end;
    border: 0;
    padding: 30px 24px 24px;
    background: var(--note-bg);
    color: var(--note-fg);
    box-shadow: 4px 6px 0 rgb(0 0 0 / 12%);
    transform: rotate(1.5deg);
  }

  .career-box::before {
    position: absolute;
    top: -12px;
    left: 50%;
    width: 76px;
    height: 24px;
    background: rgb(255 255 255 / 55%);
    content: "";
    transform: translateX(-50%) rotate(-2deg);
  }

  .career-box h2 {
    margin: 0 0 12px;
    font-size: 1.2rem;
    font-family: "Comic Sans MS", "Bradley Hand", cursive;
    font-weight: 700;
  }

  .career-box ul {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 6px 20px;
    margin: 0;
    padding-left: 20px;
  }

  .career-box li + li {
    margin-top: 0;
  }

  section {
    padding: 48px 0;
    border-top: 1px solid var(--line);
    scroll-margin-top: 76px;
  }

  .section-nav {
    position: sticky;
    top: 0;
    z-index: 10;
    display: flex;
    gap: 8px;
    overflow-x: auto;
    margin: 0 -20px;
    padding: 10px 20px;
    border-bottom: 1px solid var(--line);
    background: color-mix(in srgb, var(--bg) 94%, transparent);
    backdrop-filter: blur(10px);
  }

  .section-nav a {
    flex: 0 0 auto;
    padding: 6px 10px;
    border: 1px solid var(--line);
    border-radius: 999px;
    color: inherit;
    font-size: 0.78rem;
    text-decoration: none;
    white-space: nowrap;
  }

  .section-nav a:hover,
  .section-nav a:focus-visible {
    color: var(--bg);
    background: var(--fg);
  }

  h1 {
    font-size: clamp(2.4rem, 9vw, 4.5rem);
    line-height: 1;
    margin: 8px 0;
  }

  h2 {
    font-size: 1.5rem;
    margin: 0 0 6px;
  }

  h3 {
    font-size: 1.15rem;
    margin: 28px 0 4px;
  }

  h4 {
    font-size: 0.95rem;
    margin: 0 0 8px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .mute,
  .tag {
    color: var(--mute);
    font-size: 0.85rem;
  }

  .cmd {
    color: var(--mute);
    margin: 0 0 20px;
  }

  .top {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
    padding: 14px 0;
    color: var(--mute);
    font-size: 0.85rem;
  }

  .pills {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin: 10px 0;
  }

  .pills span {
    border: 1px solid var(--line);
    padding: 2px 10px;
    border-radius: 999px;
    font-size: 0.8rem;
  }

  .stats {
    display: flex;
    flex-wrap: wrap;
    gap: 28px;
    margin: 16px 0;
  }

  .stats b {
    display: block;
    font-size: 1.6rem;
  }

  .table {
    overflow-x: auto;
  }

  table {
    border-collapse: collapse;
    width: 100%;
    min-width: 560px;
    font-size: 0.9rem;
  }

  th,
  td {
    text-align: left;
    padding: 8px 10px;
    border-bottom: 1px solid var(--line);
  }

  .cols {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 24px;
  }

  .skills-band {
    margin-right: calc(50% - 50vw);
    margin-left: calc(50% - 50vw);
    padding: 28px max(20px, calc((100vw - 820px) / 2)) 34px;
    background: transparent;
  }

  .skills-heading {
    display: flex;
    align-items: center;
    gap: 14px;
    margin: 0 0 18px;
    color: var(--fg);
    font-size: clamp(1.25rem, 3vw, 1.65rem);
  }

  .skills-heading::after {
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, var(--line), transparent);
    content: "";
  }

  .away-subsection {
    margin: 30px 0 8px;
    padding-top: 20px;
    border-top: 1px solid var(--line);
  }

  .reading-bubble {
    margin: 18px 0 8px;
    padding: 26px 30px;
    border: 1px solid var(--line);
    border-radius: 16px;
    background: color-mix(in srgb, var(--bg) 88%, var(--fg));
  }

  .reading-label {
    margin: 0 0 18px;
    color: var(--mute);
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
  }

  .reading-entry {
    margin-top: 14px;
  }

  .reading-entry:first-of-type {
    margin-top: 0;
  }

  .reading-entry h4 {
    margin: 0 0 6px;
    font-size: 1.15rem;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .reading-entry p {
    max-width: 760px;
    margin: 0;
    font-family: ui-sans-serif, system-ui, sans-serif;
  }

  .future-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 16px;
    margin-top: 18px;
  }

  .future-column {
    min-height: 120px;
    padding: 18px;
    border: 1px solid var(--line);
    border-radius: 10px;
  }

  .future-column h4 {
    margin: 0;
    font-size: 1.15rem;
  }

  @media (max-width: 640px) {
    .reading-bubble {
      padding: 22px 18px;
    }

    .future-grid {
      grid-template-columns: 1fr;
    }

    .tines-photo {
      float: none;
      width: 100%;
      margin: 20px 0;
    }
  }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(10, minmax(58px, 1fr));
    gap: 16px;
    align-items: start;
  }

  .skill {
    display: grid;
    justify-items: center;
    gap: 7px;
    color: var(--fg);
    text-align: center;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: 0.7rem;
    font-weight: 600;
  }

  .skill-mark {
    display: grid;
    place-items: center;
    width: 42px;
    height: 42px;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: 1.55rem;
    font-weight: 800;
    line-height: 1;
  }

  .skill-logo {
    display: block;
    width: 42px;
    height: 42px;
    object-fit: contain;
  }

  @media (max-width: 720px) {
    .skills-grid {
      grid-template-columns: repeat(5, 1fr);
      row-gap: 22px;
    }
  }

  ul {
    padding-left: 20px;
  }

  .btn {
    display: inline-block;
    border: 1px solid var(--fg);
    padding: 8px 16px;
    text-decoration: none;
    margin: 6px 8px 6px 0;
  }

  .next-box {
    border: 1px solid var(--line);
    padding: 24px;
  }

  .next-links {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 16px;
    margin-top: 20px;
  }

  .contact-link {
    display: flex;
    flex-direction: column;
    gap: 4px;
    margin: 0;
  }

  .contact-detail {
    color: var(--mute);
    font-size: 0.72rem;
    overflow-wrap: anywhere;
  }

  .event-feature {
    display: grid;
    grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
    gap: 20px;
    align-items: stretch;
    max-width: 780px;
    margin-top: 28px;
  }

  .event-link {
    color: inherit;
    text-decoration: none;
  }

  .event-copy {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: clamp(18px, 2.5vw, 26px);
    color: #111;
    background: #43b96b;
    box-shadow: 12px 12px 0 #1f6b3d;
  }

  .event-copy .tag {
    align-self: flex-start;
    padding: 5px 9px;
    color: #43b96b;
    background: #111;
    font-size: 0.85rem;
    font-weight: 700;
  }

  .event-copy h3 {
    margin: 20px 0 14px;
    font-size: clamp(2rem, 4vw, 3.2rem);
    line-height: 0.95;
  }

  .event-copy p:last-child {
    max-width: 620px;
    margin: 0;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: clamp(0.95rem, 1.7vw, 1.2rem);
    font-weight: 700;
    line-height: 1.35;
  }

  .event-photo {
    display: flex;
    margin: 0;
    padding: 9px;
    border: 2px solid #444;
    background: #111;
    box-shadow: 12px 12px 0 #1f6b3d;
  }

  .event-photo img {
    display: block;
    width: 100%;
    height: auto;
    object-fit: contain;
  }

  .event-feature-reverse .event-photo {
    order: -1;
  }

  .tines-photo {
    float: right;
    width: 42%;
    max-width: 520px;
    margin: 0 0 18px 24px;
  }

  .exchange-feature {
    display: grid;
    grid-template-columns: minmax(0, 1.15fr) minmax(220px, 0.85fr);
    gap: 24px;
    align-items: center;
    margin-top: 20px;
  }

  .exchange-photo {
    margin: 0;
    padding: 8px;
    border: 1px solid var(--line);
    background: var(--bg);
  }

  .exchange-photo img {
    display: block;
    width: 100%;
    max-height: 360px;
    object-fit: cover;
  }

  .away-photo {
    max-width: 280px;
    margin: 16px 0;
  }

  .exchange-photos {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .work-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 24px;
    margin-top: 28px;
  }

  .work-card {
    position: relative;
    display: flex;
    flex-direction: column;
    min-height: 280px;
    margin-top: 42px;
    padding: 26px;
    color: #eee;
    background: #111;
    border: 2px solid #444;
    box-shadow: 10px 10px 0 #1f6b3d;
  }

  .work-link {
    color: inherit;
    text-decoration: none;
  }

  .work-card h3 {
    position: absolute;
    top: -42px;
    left: 0;
    right: 0;
    width: 100%;
    margin: 0;
    padding: 7px 14px;
    color: #111;
    background: #43b96b;
    border: 2px solid #1f6b3d;
    box-shadow: 6px 6px 0 #1f6b3d;
    font-size: 0.9rem;
    line-height: 1;
    letter-spacing: 0.04em;
  }

  .work-card .mute {
    color: #aaa;
  }

  .work-card .pills {
    margin-top: auto;
    padding-top: 18px;
  }

  .work-card .pills span {
    border-color: #666;
  }

  .work-card a {
    margin-top: 12px;
  }

  @media (max-width: 640px) {
    .intro-layout {
      grid-template-columns: 1fr;
      gap: 28px;
    }

    .career-box {
      align-self: start;
      transform: rotate(-1deg);
    }

    .career-box ul {
      grid-template-columns: 1fr;
    }

    .next-links {
      grid-template-columns: 1fr;
    }

    .event-feature {
      grid-template-columns: 1fr;
      gap: 24px;
    }

    .exchange-feature {
      grid-template-columns: 1fr;
    }

    .work-grid {
      grid-template-columns: 1fr;
    }

  }

  footer {
    padding: 30px 0;
    color: var(--mute);
    font-size: 0.85rem;
    border-top: 1px solid var(--line);
  }
  </style>
</head>
<body>
<main>

<nav class="section-nav" aria-label="Portfolio sections">
  <a href="#about">About</a>
  <a href="#ise">ISE</a>
  <a href="#work">Work</a>
  <a href="#events">Events@UL</a>
  <a href="#education">Education</a>
  <a href="#toolkit">Skills</a>
  <a href="#away">Interests</a>
  <a href="#contact">Contact</a>
</nav>

<!--<div class="top">-->
<!--  <div>LOC : IRELAND</div>-->
<!--</div>-->

<header style="padding:48px 0">
  <div class="intro-layout">
    <div>
      <p class="tag">PORTFOLIO · 2026</p>
      <h1>James Miller</h1>
      <p><em>Build big, dream bigger</em></p>
      <p><strong>Immersive Software Engineering</strong></p>
      <p>First year ISE student at the University of Limerick.</p>
      <a class="btn" href="CV.pdf" download>↓ Download CV (PDF)</a>
    </div>
    <aside class="career-box">
      <h2>Career interests</h2>
      <ul>
        <li>Software engineering</li>
        <li>Web development</li>
        <li>Game and interactive technology</li>
        <li>Systems programming</li>
        <li>Artificial intelligence</li>
      </ul>
    </aside>
  </div>
</header>

<section id="about">
  <h2>The person behind the computer</h2>
  <p>A short paragraph about you: what you are studying, which languages you work in, and what you want from your upcoming residency.</p>
</section>

<section id="ise">
  <h2>What is ISE?</h2>
  <p>Immersive Software Engineering (ISE) at the University of Limerick is an integrated five-year BSc/MSc degree. It is built around doing the work rather than only studying it.</p>
  <div class="cols">
    <div>
      <h4>Studio-based</h4>
      <p>Learning happens in collaborative studios and sprints, working in teams the way a real engineering department does.</p>
    </div>
    <div>
      <h4>Challenge-based</h4>
      <p>Modules are driven by real problems and projects, with core computing, maths and software architecture taught alongside them.</p>
    </div>
    <div>
      <h4>Residencies</h4>
      <p>Paid industry placements are part of the degree, so you graduate with substantial professional experience.</p>
    </div>
  </div>
</section>

<section id="work">
  <h2>W0RK</h2>
  <div class="work-grid">
    <article class="work-card">
      <h3>Gaarp</h3>
      <p class="mute">Devops Project hosted on AWS</p>
      <ul>
        <li>What it does and how it works.</li>
        <li>What you built or owned in it.</li>
      </ul>
      <div class="pills">
        <span>Python</span>
        <span>TensorFlow</span>
      </div>
      <a href="#">github.com/you/project-one ↗</a>
    </article>

    <article class="work-card">
      <h3>Hardware Analyser and Memory Hierarchy Explorer</h3>
      <p class="mute">Software that retrieves data from Linux files</p>
      <ul>
        <li>What it does and how it works.</li>
        <li>What you built or owned in it.</li>
      </ul>
      <div class="pills">
        <span>C</span>
        <span>SDL3</span>
      </div>
      <a href="#">github.com/you/project-two ↗</a>
    </article>

    <a class="work-card work-link" href="TreeRoute.html" aria-label="Open the TreeRoute project page">
      <h3>TreeRoute — Hackathon Winner</h3>
      <p class="mute">Hosted by Portershed · Jan 2026</p>
      <ul>
        <li>Built a pandas soil analyser in eight hours to help improve seedling survival.</li>
        <li>Won first place out of eight teams after presenting to a panel of judges.</li>
      </ul>
      <div class="pills">
        <span>Python</span>
        <span>pandas</span>
      </div>
    </a>

    <article class="work-card">
      <h3>Project Four</h3>
      <p class="mute">One-line description</p>
      <ul>
        <li>What it does and how it works.</li>
        <li>What you built or owned in it.</li>
      </ul>
      <div class="pills">
        <span>Java</span>
        <span>Git</span>
      </div>
      <a href="#">github.com/you/project-four ↗</a>
    </article>
  </div>
</section>

<section id="events">
  <h2><a href="EventsUL.html">Events@UL</a></h2>
  <a class="event-feature event-link" href="EventsUL.html#whopathon" aria-label="Open the Whopathon section">
    <div class="event-copy">
      <p class="tag">&gt; WHOPATHON</p>
      <h3>WHOPATHON</h3>
      <p>Participated in the Whopathon and talked with John Hill about his industry insights and suggestions.</p>
    </div>
    <figure class="event-photo">
      <img src="Assets/Images/Whopathon.jpeg" alt="Students taking part in the Whopathon at the University of Limerick">
    </figure>
  </a>
  <p></p>

  <a class="event-feature event-feature-reverse event-link" href="EventsUL.html#budget-2027" aria-label="Open the Budget 2027 section">
    <figure class="event-photo">
      <img src="Assets/Images/Steven.webp" alt="Steven Bartlett speaking at an event">
    </figure>
    <div class="event-copy">
      <p class="tag">&gt; BUDGET 2027</p>
      <h3>BUDGET 2027</h3>
      <p>What you did and who you met.</p>
    </div>
  </a>

  <a class="event-feature event-link" href="EventsUL.html#tines" aria-label="Open the Tines section">
    <div class="event-copy">
      <p class="tag">&gt; TINES</p>
      <h3>TINES</h3>
      <p>First year ISE students were challenged by ISE graduates at Tines to complete one of three prompts.</p>
    </div>
    <figure class="event-photo">
      <img src="Assets/Images/Tines.jpeg" alt="Students taking part in the Tines hackathon">
    </figure>
  </a>
</section>

<section id="education">
  <h2>Education</h2>

  <h3>BSc/MSc Immersive Software Engineering</h3>
  <p class="tag">University of Limerick · 09/2026 — 10/2030 · LIMERICK, IRELAND</p>
  <p>A studio-based integrated master’s with collaborative sprints, challenge-based learning and industry residencies.</p>

  <h3>St Brigid's College Loughrea</h3>
  <p class="tag">Secondary school · 2020 – 2026 · Loughrea</p>
  <p><strong>566</strong> / 625 cao points</p>
  <ul>
    <li>Computer Science — H2</li>
    <li>Maths — H3</li>
    <li>Engineering — H1</li>
  </ul>
</section>

<section id="toolkit" class="skills-band">
  <h2 class="skills-heading">Skills &amp; Technologies</h2>
  <div class="skills-grid" aria-label="Skills and technologies">
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" alt="">
      <span>Java</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="">
      <span>Python</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/c/c-original.svg" alt="">
      <span>C</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" alt="">
      <span>Rust</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original.svg" alt="">
      <span>pandas</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/astro/astro-original.svg" alt="">
      <span>Astro</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original.svg" alt="">
      <span>AWS</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="">
      <span>Docker</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" alt="">
      <span>Linux</span>
    </div>
    <div class="skill">
      <img class="skill-logo" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="">
      <span>Git</span>
    </div>
  </div>
</section>

<section id="away">
  <h2>Away from the screen</h2>
  <p class="cmd">What like I do in my spare time</p>
  <h3>Rural life</h3>
  <p>Farming</p>
  <p>Bogwork</p>
  <div class="exchange-feature">
    <div>
      <h3>Student Exchanges & Europe</h3>
      <p>During my time at Saint Brigid's College, I was privileged to represent the school through the French exchange, Erasmus German exchange and Erasmus exchange in Italy programmes, where I experienced different cultures and traditions.</p>
    </div>
    <div class="exchange-photos">
      <figure class="exchange-photo">
        <img src="Assets/Images/France.jpg" alt="A view from France during a student exchange">
      </figure>
      <figure class="exchange-photo">
        <img src="Assets/Images/italy.jpeg" alt="A view from Italy during an Erasmus exchange">
      </figure>
      <figure class="exchange-photo">
        <img src="Assets/Images/Erasmus.jpeg" alt="Students during an Erasmus exchange">
      </figure>
    </div>
  </div>
  <h3>Volleyball</h3>
  <figure class="exchange-photo away-photo">
    <img src="Assets/Images/volleyball.jpeg" alt="Playing volleyball">
  </figure>
  <h3>History</h3>
  <p>Understand the past, it is the context in which we live in</p>
  <figure class="exchange-photo away-photo">
    <img src="Assets/Images/vintage.jpeg" alt="A vintage historical image">
  </figure>
  
  <h3 class="away-subsection">Reading and Podcasts</h3>
  <div class="reading-bubble">
    <p class="reading-label">Reading, podcasts, videos</p>
    <article class="reading-entry">
      <h4>1984 - Animal Farm by George Orwell </h4>
      <p></p>
    </article>
    <article class="reading-entry">
      <h4><a href="https://shows.acast.com/the-david-mcwilliams-podcast" target="_blank" rel="noopener noreferrer">The David McWilliams Podcast ↗</a></h4>
      <p></p>
    </article>
    <article class="reading-entry">
      <h4><a href="https://stevenbartlett.com/doac/" target="_blank" rel="noopener noreferrer">The Diary Of A CEO with Steven Bartlett ↗</a></h4>
      <p></p>
    </article>
  </div>
  <h3 class="away-subsection">Future Me</h3>
  <div class="future-grid">
    <div class="future-column">
      <h4>A</h4>
    </div>

    <div class="future-column">
      <h4>Host an event at UL</h4>
      <p style="font-size: 0.875rem;">I want to share some of my interests with others, 
        ideally I would like to use the event website from the Tines Hackathon to get meet other students with similar hobbies. Some ideas I have for the event are:</p>
        <ul>
    <li>Ireland, from clan to country - the development of the island as a nation</li>
    <li>Get rich slowly - the advantages of being young and engaging in financial markets</li>
    <li>...</li>
  </ul>
    </div>
    <div class="future-column">
      <h4>C</h4>
    </div>
  </div>
</section>

<section id="contact">
  <div class="next-box">
    <h2><em>What's next?</em></h2>
    <p>For professional enquiries, email is preferred</p>
    <div class="next-links">
      <a class="btn contact-link" href="CV.pdf" download>
        <span>Download CV ↓</span>
        <span class="contact-detail">PDF document</span>
      </a>
      <a class="btn contact-link" href="mailto:jmjm3647@gmail.com" id="mail" data-email="jmjm3647@gmail.com">
        <span class="contact-label">Email · click to copy</span>
        <span class="contact-detail">jmjm3647@gmail.com</span>
      </a>

      <a class="btn contact-link" href="https://github.com/JamesM959" target="_blank" rel="noopener">
        <span>GitHub ↗</span>
        <span class="contact-detail">github.com/JamesM959</span>
      </a>
      <a class="btn contact-link" href="https://www.linkedin.com/in/jamesmiller3647" target="_blank" rel="noopener">
        <span>LinkedIn ↗</span>
        <span class="contact-detail">linkedin.com/in/jamesmiller3647</span>
      </a>
    </div>
  </div>
</section>

  <footer>Designed by <s>Caffeine and Claude</s> James Miller · [2027] Galway, Ireland</footer>
</main>

<script>
  (function () {
    const m = document.getElementById('mail');

    m.addEventListener('click', (e) => {
      e.preventDefault();

      try {
        navigator.clipboard.writeText(m.dataset.email);
        m.querySelector('.contact-label').textContent = 'Copied ✓';
      } catch (_) {
        m.querySelector('.contact-label').textContent = m.dataset.email;
      }
    });
  })();
</script>
</body>
</html>
