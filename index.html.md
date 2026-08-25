https://github.com/rananisarsb51214/Rananisar-portifolio-website-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>CYBERPUNK · PORTFOLIO</title>
  <!-- Font Awesome Icons (free) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* ----- RESET & GLOBAL ----- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', 'Orbitron', 'Courier New', monospace;
    }

    body {
      background: #0b0d15;
      color: #b0f0ff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 1.5rem;
      background-image: radial-gradient(circle at 20% 30%, #1a2a3a 0%, #0a0c14 90%);
    }

    /* ----- GLASS/CYBER CARD ----- */
    .portfolio-card {
      max-width: 1200px;
      width: 100%;
      background: rgba(8, 12, 25, 0.65);
      backdrop-filter: blur(12px) saturate(180%);
      -webkit-backdrop-filter: blur(12px) saturate(180%);
      border: 1px solid rgba(0, 255, 255, 0.25);
      border-radius: 3.5rem 1.5rem 3.5rem 1.5rem;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.8), 0 0 0 2px #00ffff22, 0 0 30px #00ffff33;
      padding: 2.5rem 2rem;
      transition: all 0.2s ease;
      position: relative;
      overflow: hidden;
    }

    /* glitch line effect */
    .portfolio-card::before {
      content: '';
      position: absolute;
      top: -2px;
      left: -2px;
      right: -2px;
      bottom: -2px;
      background: repeating-linear-gradient(45deg, #0ff1, #f0f 0.5px, transparent 6px, transparent 12px);
      opacity: 0.08;
      pointer-events: none;
      border-radius: inherit;
      z-index: 0;
    }

    /* ----- SYBERPUNK LOGO (live) ----- */
    .logo-syber {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-size: 2.4rem;
      font-weight: 700;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: #0ff;
      text-shadow: 0 0 10px #0ff, 0 0 30px #0ff8, 0 0 80px #f0f8;
      background: linear-gradient(135deg, #f0f, #0ff, #f0f);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: flicker 3s infinite alternate;
      position: relative;
      z-index: 2;
    }

    .logo-syber i {
      font-size: 2.8rem;
      -webkit-text-fill-color: initial;
      color: #f0f;
      filter: drop-shadow(0 0 12px #f0f) drop-shadow(0 0 25px #0ff);
      animation: spinGlow 8s linear infinite;
    }

    @keyframes spinGlow {
      0% { transform: rotate(0deg) scale(1); filter: drop-shadow(0 0 8px #f0f); }
      50% { transform: rotate(180deg) scale(1.1); filter: drop-shadow(0 0 25px #0ff); }
      100% { transform: rotate(360deg) scale(1); filter: drop-shadow(0 0 8px #f0f); }
    }

    @keyframes flicker {
      0% { opacity: 0.95; text-shadow: 0 0 8px #0ff, 0 0 20px #f0f; }
      25% { opacity: 1; text-shadow: 0 0 15px #f0f, 0 0 40px #0ff; }
      50% { opacity: 0.9; text-shadow: 0 0 5px #0ff, 0 0 15px #f0f; }
      75% { opacity: 1; text-shadow: 0 0 25px #f0f, 0 0 60px #0ff; }
      100% { opacity: 0.95; text-shadow: 0 0 10px #0ff, 0 0 30px #f0f; }
    }

    /* ----- HEADER / NAV ----- */
    .cyber-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 2.5rem;
      border-bottom: 1px dashed #0ff6;
      padding-bottom: 1.2rem;
      position: relative;
      z-index: 2;
    }

    .tagline {
      font-size: 0.9rem;
      background: #0ff1;
      padding: 0.3rem 1.2rem;
      border-radius: 40px;
      border: 1px solid #0ff5;
      color: #b0f5ff;
      letter-spacing: 2px;
      backdrop-filter: blur(4px);
      box-shadow: 0 0 20px #0ff3;
    }

    .tagline i {
      margin-right: 8px;
      color: #f0f;
    }

    /* ----- GRID LAYOUT ----- */
    .grid-punk {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 2rem;
      position: relative;
      z-index: 2;
    }

    @media (max-width: 780px) {
      .grid-punk {
        grid-template-columns: 1fr;
        gap: 2rem;
      }
      .portfolio-card {
        padding: 1.8rem 1.2rem;
      }
    }

    /* ----- LEFT: PROFILE & BIO ----- */
    .profile-area {
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .avatar-glitch {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      flex-wrap: wrap;
    }

    .glitch-frame {
      width: 110px;
      height: 110px;
      border-radius: 50%;
      background: #111;
      border: 2px solid #0ff;
      box-shadow: 0 0 30px #0ff6, 0 0 10px #f0f6;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 4.2rem;
      color: #f0f;
      text-shadow: 0 0 20px #f0f, 0 0 40px #0ff;
      animation: glitchPulse 2s infinite alternate;
      position: relative;
      overflow: hidden;
    }

    .glitch-frame::after {
      content: '';
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(0deg, #0ff2, #f0f2, transparent 8px);
      mix-blend-mode: screen;
      pointer-events: none;
      animation: scan 4s linear infinite;
    }

    @keyframes scan {
      0% { transform: translateY(-100%); }
      100% { transform: translateY(100%); }
    }

    @keyframes glitchPulse {
      0% { border-color: #0ff; box-shadow: 0 0 20px #0ff4, 0 0 40px #f0f3; }
      100% { border-color: #f0f; box-shadow: 0 0 40px #f0f5, 0 0 80px #0ff4; }
    }

    .glitch-frame i {
      animation: spinGlow 12s linear infinite;
    }

    .bio h1 {
      font-size: 2.4rem;
      font-weight: 600;
      background: linear-gradient(45deg, #f0f, #0ff);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: 2px;
      text-shadow: 0 0 30px #f0f5;
    }

    .bio .title-role {
      color: #aaf0ff;
      font-size: 1.1rem;
      letter-spacing: 3px;
      border-left: 4px solid #f0f;
      padding-left: 0.8rem;
      margin-top: 0.2rem;
    }

    .bio p {
      margin-top: 0.8rem;
      color: #c0e0ff;
      line-height: 1.6;
      font-weight: 300;
      border: 1px solid #0ff3;
      padding: 0.8rem 1rem;
      border-radius: 20px 4px 20px 4px;
      background: #0a101f80;
      backdrop-filter: blur(4px);
    }

    /* stats */
    .stats-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      margin-top: 0.5rem;
    }

    .stat-item {
      background: #101827cc;
      padding: 0.6rem 1.2rem;
      border-radius: 40px;
      border: 1px solid #0ff5;
      backdrop-filter: blur(4px);
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 0 20px #0ff2;
    }

    .stat-item i {
      color: #f0f;
      width: 20px;
    }

    /* ----- RIGHT: SKILLS & SOCIAL (live) ----- */
    .skills-social {
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
    }

    .section-title {
      font-size: 1.1rem;
      letter-spacing: 4px;
      color: #0ff;
      text-transform: uppercase;
      border-bottom: 2px solid #f0f5;
      padding-bottom: 0.3rem;
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .section-title i {
      color: #f0f;
      font-size: 1.4rem;
    }

    .skill-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
    }

    .skill-tag {
      background: #0d1424;
      padding: 0.4rem 1.2rem;
      border-radius: 30px;
      border: 1px solid #0ff7;
      font-size: 0.8rem;
      font-weight: 500;
      letter-spacing: 1px;
      color: #d0f0ff;
      transition: all 0.2s;
      box-shadow: 0 0 12px #0ff2;
      backdrop-filter: blur(4px);
      animation: tagFloat 3s infinite alternate ease-in-out;
    }

    .skill-tag:nth-child(odd) { animation-delay: 0.3s; border-color: #f0f7; }
    .skill-tag:nth-child(3n) { animation-delay: 0.7s; }

    @keyframes tagFloat {
      0% { transform: translateY(0px); box-shadow: 0 0 8px #0ff3; }
      100% { transform: translateY(-5px); box-shadow: 0 0 25px #f0f5; }
    }

    .social-links {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      margin-top: 0.4rem;
    }

    .social-link {
      background: #0a111f;
      padding: 0.6rem 1.5rem;
      border-radius: 40px;
      border: 1px solid #0ff6;
      color: #b0f0ff;
      text-decoration: none;
      font-size: 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      transition: 0.3s;
      backdrop-filter: blur(4px);
      box-shadow: 0 0 16px #0ff2;
    }

    .social-link i {
      font-size: 1.3rem;
      color: #f0f;
      transition: 0.3s;
    }

    .social-link:hover {
      background: #0ff2;
      border-color: #f0f;
      color: #0b0d15;
      box-shadow: 0 0 40px #f0f6, 0 0 80px #0ff4;
      transform: scale(1.03) translateY(-3px);
    }

    .social-link:hover i {
      color: #0b0d15;
      transform: rotate(15deg) scale(1.2);
    }

    /* ----- PROJECT SNIPPET (cyber) ----- */
    .project-preview {
      grid-column: 1 / -1;
      margin-top: 1rem;
      background: #0d1424cc;
      border: 1px solid #f0f5;
      border-radius: 40px 8px 40px 8px;
      padding: 1.5rem 1.8rem;
      backdrop-filter: blur(8px);
      box-shadow: inset 0 0 40px #0ff1, 0 0 30px #f0f2;
      transition: 0.3s;
    }

    .project-preview:hover {
      box-shadow: inset 0 0 60px #0ff3, 0 0 60px #f0f4;
    }

    .project-preview h3 {
      display: flex;
      align-items: center;
      gap: 12px;
      color: #f0f;
      text-shadow: 0 0 20px #f0f;
      font-size: 1.3rem;
    }

    .project-preview h3 i {
      color: #0ff;
    }

    .project-preview a {
      color: #0ff;
      text-decoration: none;
      border-bottom: 2px dotted #f0f6;
      word-break: break-all;
      transition: 0.2s;
    }

    .project-preview a:hover {
      color: #f0f;
      border-bottom: 2px solid #0ff;
      text-shadow: 0 0 20px #0ff;
    }

    .live-indicator {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-top: 6px;
      font-size: 0.85rem;
      color: #0ff;
      animation: blink 1.4s infinite;
    }

    @keyframes blink {
      0% { opacity: 0.4; }
      50% { opacity: 1; text-shadow: 0 0 20px #0ff; }
      100% { opacity: 0.4; }
    }

    /* footer */
    .cyber-footer {
      margin-top: 2.5rem;
      border-top: 1px solid #0ff3;
      padding-top: 1.2rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      font-size: 0.75rem;
      color: #6a8a9a;
      letter-spacing: 1px;
      position: relative;
      z-index: 2;
    }

    .cyber-footer a {
      color: #6a9aaa;
      text-decoration: none;
      margin: 0 6px;
      transition: 0.2s;
    }

    .cyber-footer a:hover {
      color: #0ff;
      text-shadow: 0 0 12px #0ff;
    }

    .footer-icons i {
      margin: 0 4px;
      color: #f0f6;
    }

    /* scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      background: #0b0d15;
    }
    ::-webkit-scrollbar-thumb {
      background: #0ff;
      border-radius: 20px;
      box-shadow: 0 0 30px #0ff;
    }
  </style>
</head>
<body>
  <div class="portfolio-card">

    <!-- SYBERPUNK LOGO (live) -->
    <div class="logo-syber">
      <i class="fas fa-skull"></i>
      <span>SYBERPUNK</span>
      <i class="fas fa-code"></i>
    </div>

    <!-- HEADER -->
    <header class="cyber-header">
      <div class="tagline">
        <i class="fas fa-bolt"></i> PORTFOLIO · 2084
      </div>
      <div style="display: flex; gap: 12px; align-items: center;">
        <span style="color: #0ff; font-size: 0.8rem;"><i class="fas fa-circle" style="color: #f0f; font-size: 0.5rem;"></i> LIVE</span>
        <span style="background: #0ff2; padding: 0.2rem 1rem; border-radius: 30px; border: 1px solid #0ff5;">v.2.0</span>
      </div>
    </header>

    <!-- MAIN GRID -->
    <div class="grid-punk">

      <!-- LEFT: profile -->
      <div class="profile-area">
        <div class="avatar-glitch">
          <div class="glitch-frame">
            <i class="fas fa-user-astronaut"></i>
          </div>
          <div class="bio">
            <h1>RANANISAR</h1>
            <div class="title-role"><i class="fas fa-crown" style="color: #f0f; margin-right: 6px;"></i> CYBER ENGINEER</div>
            <p><i class="fas fa-quote-left" style="color: #f0f; margin-right: 6px;"></i> Build the future. Break the grid. <i class="fas fa-quote-right" style="color: #f0f; margin-left: 6px;"></i></p>
          </div>
        </div>

        <div class="stats-grid">
          <div class="stat-item"><i class="fas fa-code"></i> 12+ projects</div>
          <div class="stat-item"><i class="fas fa-users"></i> 2.4k+ followers</div>
          <div class="stat-item"><i class="fas fa-rocket"></i> 8 active</div>
        </div>

        <!-- extra glitch -->
        <div style="margin-top: 0.5rem; display: flex; gap: 8px; flex-wrap: wrap;">
          <span style="background: #f0f2; padding: 0.2rem 1rem; border-radius: 30px; border: 1px solid #f0f5; font-size: 0.7rem;"><i class="fas fa-location-dot"></i> Neo-Tokyo</span>
          <span style="background: #0ff2; padding: 0.2rem 1rem; border-radius: 30px; border: 1px solid #0ff5; font-size: 0.7rem;"><i class="fas fa-calendar"></i> EST. 2026</span>
        </div>
      </div>

      <!-- RIGHT: skills + social -->
      <div class="skills-social">
        <div>
          <div class="section-title"><i class="fas fa-microchip"></i> CORE PROTOCOLS</div>
          <div class="skill-tags">
            <span class="skill-tag">#JavaScript</span>
            <span class="skill-tag">#React</span>
            <span class="skill-tag">#Node</span>
            <span class="skill-tag">#Python</span>
            <span class="skill-tag">#CyberSec</span>
            <span class="skill-tag">#UI/UX</span>
            <span class="skill-tag">#Web3</span>
            <span class="skill-tag">#AI</span>
          </div>
        </div>

        <div>
          <div class="section-title"><i class="fas fa-satellite-dish"></i> NETWORK</div>
          <div class="social-links">
            <a href="#" class="social-link"><i class="fab fa-github"></i> github</a>
            <a href="#" class="social-link"><i class="fab fa-linkedin"></i> linkedin</a>
            <a href="#" class="social-link"><i class="fab fa-twitter"></i> x</a>
            <a href="#" class="social-link"><i class="fab fa-discord"></i> discord</a>
          </div>
        </div>
      </div>

      <!-- PROJECT PREVIEW with live link -->
      <div class="project-preview">
        <h3><i class="fas fa-folder-open"></i> FEATURED REPO</h3>
        <div style="display: flex; flex-wrap: wrap; align-items: baseline; gap: 8px; margin-top: 6px;">
          <i class="fas fa-link" style="color: #f0f;"></i>
          <a href="https://github.com/rananisarsb51214/Rananisar-portfolio-website-" target="_blank">
            github.com/rananisarsb51214/Rananisar-portfolio-website-
          </a>
        </div>
        <div class="live-indicator">
          <i class="fas fa-circle" style="color: #0f0; font-size: 0.6rem;"></i> LIVE · SYBERPUNK EDITION
          <i class="fas fa-bolt" style="margin-left: 12px; color: #f0f;"></i>
        </div>
        <div style="font-size: 0.8rem; margin-top: 8px; color: #7ab0c0;">
          <i class="fas fa-tag"></i> portfolio · react · three.js · cyber
        </div>
      </div>
    </div>

    <!-- FOOTER (github style) -->
    <footer class="cyber-footer">
      <div>
        <i class="fas fa-copyright"></i> 2026 GitHub, Inc. 
        <span style="margin: 0 8px;">|</span>
        <a href="#">Terms</a> · <a href="#">Privacy</a> · <a href="#">Security</a> · <a href="#">Status</a>
      </div>
      <div class="footer-icons">
        <i class="fas fa-shield-halved"></i>
        <i class="fas fa-user-secret"></i>
        <i class="fas fa-cloud"></i>
      </div>
    </footer>

  </div>

  <!-- tiny JavaScript for extra live effect (clock / pulse) -->
  <script>
    (function() {
      // add a small glitch effect: change the logo text color periodically (already animated via CSS)
      // but we also update a "live" indicator in footer
      const footer = document.querySelector('.cyber-footer');
      if (footer) {
        const span = document.createElement('span');
        span.style.marginLeft = '12px';
        span.style.color = '#f0f';
        span.style.fontSize = '0.7rem';
        span.innerHTML = '<i class="fas fa-sync-alt fa-fw"></i> LIVE';
        footer.appendChild(span);
      }

      // add a tiny pulse to the project preview (extra)
      const proj = document.querySelector('.project-preview');
      if (proj) {
        setInterval(() => {
          proj.style.transition = 'box-shadow 0.2s';
          proj.style.boxShadow = 'inset 0 0 60px #f0f3, 0 0 80px #0ff5';
          setTimeout(() => {
            proj.style.boxShadow = 'inset 0 0 40px #0ff1, 0 0 30px #f0f2';
          }, 300);
        }, 3000);
      }

      // console easter egg
      console.log('%c⚡ SYBERPUNK PORTFOLIO ⚡', 'font-size:24px; color:#0ff; background:#0a0c14; padding:8px; border:2px solid #f0f;');
      console.log('%c👾 LIVE EDITION 2084', 'color:#f0f; font-size:14px;');
    })();
  </script>
</body>
</html>