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

  .education-table {
    max-width: 330px;
    margin-top: 24px;
    overflow-x: auto;
  }

  .education-table table {
    min-width: 0;
    table-layout: fixed;
    font-size: 0.85rem;
  }

  .education-table th:first-child,
  .education-table td:first-child {
    width: 58%;
  }

  .education-table th:nth-child(2),
  .education-table td:nth-child(2) {
    width: 24%;
    text-align: left;
  }

  .education-table th,
  .education-table td {
    padding: 8px 0;
  }

  .education-table th:not(:first-child),
  .education-table td:not(:first-child) {
    text-align: right;
  }

  .education-table tbody tr:last-child td {
    border-bottom: 2px solid #19aee8;
  }

  .education-total {
    display: flex;
    justify-content: space-between;
    padding-top: 14px;
    font-size: 0.85rem;
    font-weight: 700;
  }

  .education-total strong {
    color: #19aee8;
    font-weight: 700;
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
    margin-top: 12px;
    padding: 14px 16px;
    border: 1px solid var(--line);
    border-radius: 10px;
    background: color-mix(in srgb, var(--bg) 94%, var(--fg));
  }

  .reading-entry:first-of-type {
    margin-top: 0;
  }

  .reading-entry h4 {
    margin: 0;
    font-size: 1rem;
    line-height: 1.35;
  }

  .reading-entry p {
    max-width: 760px;
    margin: 8px 0 0;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: 0.9rem;
    line-height: 1.5;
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

  .future-column p {
    margin: 12px 0 0;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: 0.9rem;
    line-height: 1.55;
  }

  .future-column ul {
    margin: 12px 0 0;
    padding-left: 20px;
    font-family: ui-sans-serif, system-ui, sans-serif;
    font-size: 0.9rem;
    line-height: 1.55;
  }

  .toolkit-photos {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 16px;
    margin-top: 20px;
  }

  .toolkit-photos figure {
    margin: 0;
  }

  .toolkit-photos img {
    display: block;
    width: 100%;
    max-height: 280px;
    object-fit: cover;
    border: 1px solid var(--line);
    border-radius: 10px;
  }

  .development-link {
    display: block;
    color: inherit;
    text-decoration: none;
  }

  .development-link:hover h3,
  .development-link:focus-visible h3 {
    color: #43b96b;
  }

  #development {
    border-bottom: 0;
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
    font-size: clamp(1.35rem, 3vw, 2.2rem);
    line-height: 0.95;
  }

  .event-copy h3 span {
    font-weight: 400;
    font-size: 0.68em;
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

  .event-feature-text .event-copy {
    grid-column: 1 / -1;
  }

  .event-photo-placeholder {
    min-height: 220px;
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

  #away {
    padding: 32px;
    border: 1px solid #234a68;
    border-radius: 16px;
    background: #0f3048;
  }

  #away > h2 {
    margin-top: 0;
  }

  #away > h3:not(.away-subsection) {
    margin: 24px 0 0;
    padding: 22px 24px 8px;
    border: 1px solid #234a68;
    border-bottom: 0;
    border-radius: 12px 12px 0 0;
    background: #102d43;
  }

  #away > p:not(.cmd) {
    margin: 0;
    padding: 0 24px 12px;
    background: #102d43;
  }

  #away > .away-photo {
    max-width: none;
    margin: 0;
    padding: 16px 24px 24px;
    border: 1px solid #234a68;
    border-top: 0;
    border-radius: 0 0 12px 12px;
    background: #102d43;
    box-shadow: none;
  }

  #away .exchange-feature,
  #away .reading-bubble,
  #away .future-grid {
    margin-top: 24px;
    padding: 24px;
    border: 1px solid #234a68;
    border-radius: 12px;
    background: #102d43;
  }

  .exchange-photos {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .rural-photos {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
    max-width: 700px;
    margin: 0;
  }

  .rural-photos figure {
    margin: 0;
  }

  .rural-life {
    margin: 24px 0;
    padding: 24px;
    border: 1px solid #234a68;
    border-radius: 12px;
    background: #102d43;
  }

  .rural-life h3 {
    margin: 0 0 18px;
  }

  .rural-life figcaption {
    margin: 0 0 8px;
    color: var(--fg);
    font-weight: 700;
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

  .work-card li,
  .work-card .pills span,
  .work-card a {
    color: #eee;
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
  <a href="#about">Home</a>
  <a href="#values">About Me</a>
  <a href="#ise">ISE</a>
  <a href="#work">Projects</a>
  <a href="#education">Education</a>
  <a href="#toolkit">Skills</a>
  <a href="#events">Events@UL</a>
  <a href="#away">Interests</a>
  <a href="#contact">Contact</a>
</nav>

<!--<div class="top">-->
<!--  <div>LOC : IRELAND</div>-->
<!--</div>-->

<header id="about" style="padding:48px 0">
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
        <li>Backend engineering</li>
        <li>Machine learning and AI</li>
        <li>Embedded systems</li>
      </ul>
    </aside>
  </div>
</header>

<section id="values">
  <h2>About Me</h2>
  <p>Hi, I'm James, a curious student at ISE learning how to put products into production while having fun. I aspire to be a trustworthy team member who can work outside my comfort zone and tackle any problem that comes my way.</p>
  <h3>Values</h3>
  <p>Key values and ideas that influence me.</p>
  <ul>
    <li>Ambition: I have one life, so what do I want to do with it? With so many opportunities, I want to aim high and take chances, knowing I can try again.</li>
    <li>Honesty: Being true to myself and others.</li>
    <li>Responsibility: Own what I have done, whether good or bad.</li>

    <p>These are all found in teamwork and are necessary to collaborate and solve problems. While some software engineers like to work alone, working together brings new ideas, perspectives and solutions.</p>
  </ul>
</section>

<section id="ise">
  <h2>What is ISE?</h2>
  <p>Immersive Software Engineering (ISE) at the University of Limerick is an integrated four-year BSc/MSc degree. It is built around doing the work rather than only studying it.</p>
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
  <h2>Projects</h2>
  <div class="work-grid">
    <a class="work-card work-link" href="Projects.html#gaarp" aria-label="Open the Gaarp project">
      <h3>Gaarp</h3>
      
      <p>A collaborative portfolio site where users can contribute their financial analysis.</p>
      <p class="mute">DevOps project hosted on AWS</p>
      <div class="pills">
        <span>AWS</span>
        <span>Docker</span>
        <span>CI/CD Workflows</span>
        <span>GitHub Actions</span>
      </div>
    </a>

    <a class="work-card work-link" href="Projects.html#hardware-analyser" aria-label="Open the Hardware Analyser project">
      <h3>Hardware Analyser</h3>
      <p>A program in Java that retrieves data from Linux files and outputs details about the system</p>
      <ul>
        <li>Memory Hierarchy Explorer</li>
        <li>Exclusive to Linux</li>
        <li>Reads system information files, e.g. CPU, RAM, USB and PCI buses.</li>
      </ul>
      <div class="pills">
        <span>Java</span>
        <span>Git</span>
        <span>GitHub</span>
      </div>
    </a>

    <a class="work-card work-link" href="Projects.html#treeroute" aria-label="Open the TreeRoute project">
      <h3>TreeRoute</h3>
      
      
        <p>A soil analyser built in eight hours to help improve seedling survival and
        won first place out of eight teams after presenting to a panel of judges.</p>
      
      <p class="mute">Hackathon hosted by Portershed · Jan 2026</p>
      <div class="pills">
        <span>Python</span>
        <span>pandas</span>
      </div>
    </a>

    <a class="work-card work-link" href="Projects.html#noted" aria-label="Open the Noted project">
      <h3>Noted</h3>
      <p>Event-hosting site made on 3B</p>
      <ul>
        <li>Allows organisers to host events without having to manually handle money.</li>
        <li>For more information about its creation, see Events.</li>
      </ul>
      <div class="pills">
        <span>3B</span>
        <span>Git</span>
      </div>
    </a>
  </div>
</section>

<section id="education">
  <h2>Education</h2>

  <h3>BSc/MSc Immersive Software Engineering</h3>
  <p class="tag">University of Limerick · 09/2026 — 10/2030 · LIMERICK, IRELAND</p>
  <p>A studio-based integrated master’s with collaborative sprints, challenge-based learning and industry residencies.</p>

  <h3>St Brigid's College Loughrea</h3>
  <p class="tag">Secondary school · 2020 – 2026 · Loughrea</p>
  <div class="education-table">
    <h3>Leaving Certificate</h3>
    <table>
      <thead>
        <tr>
          <th scope="col">Subject</th>
          <th scope="col">Level</th>
          <th scope="col">Mark</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Computer Science</td>
          <td>Higher</td>
          <td>H2</td>
        </tr>
        <tr>
          <td>Maths</td>
          <td>Higher</td>
          <td>H3</td>
        </tr>
        <tr>
          <td>Engineering</td>
          <td>Higher</td>
          <td>H1</td>
        </tr>
        <tr>
          <td>Gaeilge</td>
          <td>Higher</td>
          <td>H2</td>
        </tr>
        <tr>
          <td>English</td>
          <td>Higher</td>
          <td>H3</td>
        </tr>
        <tr>
          <td>History</td>
          <td>Higher</td>
          <td>H1</td>
        </tr>
        <tr>
          <td>Agricultural Science</td>
          <td>Higher</td>
          <td>H2</td>
        </tr>
      </tbody>
    </table>
    <div class="education-total">
      <span>Total points</span>
      <strong>566 / 625</strong>
    </div>
  </div>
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
      <img src="Assets/Images/Steven.webp" alt="Stephen Kinsella speaking at an event">
    </figure>
    <div class="event-copy">
      <p class="tag">&gt; BUDGET 2027</p>
      <h3>BUDGET 2027</h3>
      <p>Attended a talk with Stephen Kinsella, discussing the new budget, the decision-making process and the effects it will have on Irish society.</p>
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

  <a class="event-feature event-feature-reverse event-link" href="EventsUL.html#shannonside-capital" aria-label="Open the Shannonside Capital section">
    <div class="event-copy">
      <p class="tag">&gt; SHANNONSIDE CAPITAL</p>
      <h3>SHANNONSIDE CAPITAL</h3>
      <p>A residency talk with Brian Flynn.</p>
    </div>
    <figure class="event-photo">
      <img src="Assets/Images/Shannonside.jpg" alt="Shannonside Capital residency talk">
    </figure>
  </a>

  <a class="event-feature event-feature-reverse event-link" href="EventsUL.html#eoin-p-obrien" aria-label="Open the Eoin P. O'Brien section">
    <div class="event-copy">
      <p class="tag">&gt; EOIN P. O'BRIEN</p>
      <h3>Eoin P. O'Brien <span>— how to pivot</span></h3>
      <p>Eoin explained the startup and investment process, focusing on flexibility, knowing your customer, and the ability to pivot to new solutions.</p>
    </div>
    <figure class="event-photo">
      <img src="Assets/Images/Eoin.jpg" alt="Eoin P. O'Brien speaking at an event">
    </figure>
  </a>

  <a class="event-feature event-link" href="EventsUL.html#george-dierberger" aria-label="Open the George Dierberger section">
    <div class="event-copy">
      <p class="tag">&gt; GEORGE DIERBERGER</p>
      <h3>George Dierberger <span>— dealing with failure</span></h3>
      <p>George showed how failure can be part of enterprise and why resilience is essential when projects face challenges.</p>
    </div>
    <figure class="event-photo">
      <img src="Assets/Images/George.jpeg" alt="George Dierberger speaking at an event">
    </figure>
  </a>
</section>

<section id="development">
  <a class="development-link" href="Development.html">
  <h3>Library Skills Programme and Assignment Toolkit</h3>
  </a>
</section>

<section id="away">
  <h2>Away from the screen</h2>
  <p class="cmd">What I like to do in my spare time</p>
  <div class="rural-life">
    <h3>Rural life</h3>
    <div class="rural-photos" aria-label="Rural life photos">
      <figure class="exchange-photo">
        <figcaption>Bogwork</figcaption>
      <img src="Assets/Images/bog.jpeg" alt="Bogwork in rural Galway">
      </figure>
      <figure class="exchange-photo">
        <figcaption>Farming</figcaption>
      <img src="Assets/Images/sheep.jpeg" alt="Sheep on the farm">
      </figure>
    </div>
  </div>
  <div class="exchange-feature">
    <div>
      <h3>Student Exchanges & Europe</h3>
      <p>During my time at Saint Brigid's College, I was privileged to represent the school through the French exchange, Erasmus German exchange and transition year trip to Italy, where I experienced different cultures and traditions.</p>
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
  <p>Understanding the past provides the context for the present.</p>
  <figure class="exchange-photo away-photo">
    <img src="Assets/Images/vintage.jpeg" alt="A vintage historical image">
  </figure>
  
  <h3 class="away-subsection">Reading and Podcasts</h3>
  <div class="reading-bubble">
    <p class="reading-label">Reading, podcasts, videos</p>
    
    <article class="reading-entry">
      <h4><a href="https://shows.acast.com/the-david-mcwilliams-podcast" target="_blank" rel="noopener noreferrer">The David McWilliams Podcast ↗</a></h4>
      <p>Economics, politics, and society with an Irish perspective.</p>
    </article>
    <article class="reading-entry">
      <h4><a href="https://stevenbartlett.com/doac/" target="_blank" rel="noopener noreferrer">The Diary Of A CEO with Steven Bartlett ↗</a></h4>
      <p>Long-form conversations with entrepreneurs, thinkers, and leaders.</p>
    </article>
    <article class="reading-entry">
      <h4>Data Science from Scratch by Joel Grus</h4>
      <p>A practical introduction to the ideas behind data science.</p>
    </article>
    <article class="reading-entry">
      <h4>Buffettology by Mary Buffett</h4>
      <p>How long-term investors value businesses. </p>
    </article>
    <article class="reading-entry">
      <h4>Zero to One by Peter Thiel</h4>
      <p>Recommended by Brian Flynn </p>
    </article>
    <article class="reading-entry">
      <h4>1984 and Animal Farm — George Orwell</h4>
      <p>Classic novels exploring authoritarianism, propaganda, and power.</p>
    </article>
  </div>
  <h3 class="away-subsection">My Aspirations</h3>
  <div class="future-grid">
    <div class="future-column">
      <h4>Getting ready for Residencies</h4>
      <p>I am now halfway to R1 and R2. I have done so much at ISE, but I still feel there is much more to learn and achieve. In preparation I am:</p>
      <ul>
        <li>Engaging in as many events and learning opportunities as possible.</li>
        <li>Developing projects by myself and in teams.</li>
      </ul>
    </div>

    <div class="future-column">
      <h4>Host an event at UL</h4>
      <p>By May 1st, I want to hold an event and share some of my interests with others. Ideally, I would like to use the event website from the Tines Hackathon to meet other students with similar hobbies.
        Some ideas I have for the event are:</p>
      <ul>
        <li>Ireland - from clans to country</li>
        <li>Get rich slowly — the advantages of engaging in financial markets early</li>
        <li>Boom or bust — a brainstorming session for young entrepreneurs</li>
      </ul>
    </div>
    <div class="future-column">
      <h4>Users</h4>
      <p>Continually develop and market my projects instead of letting them sit unused in a GitHub repository.
       I hope to have concurrent users before 2028, starting with Gaarp as a hub to teach myself and others financial analysis, and Noted to create and host events.</p>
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

 