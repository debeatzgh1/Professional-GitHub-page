<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        :root {
            --gh-bg: #0d1117;
            --gh-border: #30363d;
            --hustle-accent: #238636;
            --text-gray: #8b949e;
        }

        /* 1. Slim Top Overlay Banner */
        .mini-hustle-card {
            position: fixed;
            top: 10px; /* Positioned at the top */
            left: 50%;
            transform: translateX(-50%);
            width: 90%;
            max-width: 450px; /* Narrower for a cleaner look */
            background: var(--gh-bg);
            border: 1px solid var(--gh-border);
            border-radius: 8px; /* Slightly sharper professional corners */
            padding: 10px 15px;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(0,0,0,0.6);
            z-index: 1000;
            overflow: hidden;
            display: flex;
            align-items: center;
            gap: 12px;
            animation: borderPulse 4s infinite;
        }

        @keyframes borderPulse {
            0% { border-color: var(--gh-border); }
            50% { border-color: var(--hustle-accent); box-shadow: 0 0 10px rgba(35, 134, 54, 0.2); }
            100% { border-color: var(--gh-border); }
        }

        /* 2. Compact Auto-Slide Content */
        .slide-container {
            flex-grow: 1;
        }

        .slide-text {
            display: none;
            font-size: 0.8rem; /* Smaller font for top overlay */
            line-height: 1.2;
            color: white;
            animation: fadeSlide 0.5s ease;
        }

        .slide-text.active { display: block; }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(-5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hustle-tag {
            background: var(--hustle-accent);
            color: white;
            font-size: 0.65rem;
            font-weight: bold;
            padding: 2px 6px;
            border-radius: 4px;
            text-transform: uppercase;
            white-space: nowrap;
        }

        /* 3. Full-Screen Iframe Overlay */
        #iframe-overlay {
            position: fixed;
            top: 0; left: 0; 
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.9);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            backdrop-filter: blur(8px);
        }

        .iframe-container {
            width: 95%; /* Wider for GitHub Page tools */
            max-width: 1200px;
            height: 90vh;
            background: #ffffff;
            border-radius: 12px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0,0,0,0.5);
        }

        .close-iframe {
            position: absolute;
            top: 10px;
            left: 15px;
            background: #f85149;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            z-index: 10001;
            font-weight: bold;
            font-size: 0.8rem;
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
    </style>
</head>
<body>

    <div class="mini-hustle-card" onclick="openHustleKit()">
        <span class="hustle-tag">NEW</span>
        
        <div class="slide-container">
            <div class="slide-text active">
                <strong>Side Hustle Tools:</strong> Launch your digital business today.
            </div>
            
            <div class="slide-text">
                <strong>Entrepreneur Ideas:</strong> Thrive in the digital economy.
            </div>

            <div class="slide-text">
                <strong>One-Stop Place:</strong> Everything you need online.
            </div>
        </div>

        <span style="color: var(--text-gray); font-size: 1rem;">›</span>
    </div>

    <div id="iframe-overlay" onclick="closeHustleKit(event)">
        <div class="iframe-container" onclick="event.stopPropagation()">
            <button class="close-iframe" onclick="closeHustleKit(event)">CLOSE [X]</button>
            <iframe src="https://debeatzgh1.github.io/-/" title="Side Hustle Starter Kit"></iframe>
        </div>
    </div>

    <script>
        // Auto-Slide Logic
        let currentSlide = 0;
        const slides = document.querySelectorAll('.slide-text');
        
        function rotateSlides() {
            slides[currentSlide].classList.remove('active');
            currentSlide = (currentSlide + 1) % slides.length;
            slides[currentSlide].classList.add('active');
        }

        setInterval(rotateSlides, 3500); 

        // Iframe Open/Close Logic
        function openHustleKit() {
            document.getElementById('iframe-overlay').style.display = 'flex';
            document.body.style.overflow = 'hidden'; // Prevent background scroll
        }

        function closeHustleKit(event) {
            document.getElementById('iframe-overlay').style.display = 'none';
            document.body.style.overflow = 'auto'; // Restore scroll
        }
    </script>









<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0b1220">
  <meta name="description" content="Explore the DeBeatz workspace, updates, tools, and resources.">
  <title>DeBeatz | Workspace</title>

  <style>
    :root {
      color-scheme: light;
      --ink: #172033;
      --muted: #64748b;
      --line: #e2e8 --surface: #fff;
      --canvas: #f5f7fb;
      --blue: #2563eb;
      --shadow: 0 18px 55px rgba(15, 23, 42, .12);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont,
        "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 50% -20%, #e8efff 0, transparent 55%),
        var(--canvas);
    }

    a { color: inherit; }

    .page {
      width: min(1080px, calc(100% - 32px));
      margin: 48px auto 120px;
    }

    .hero {
      margin: 0 0 24px;
      padding: clamp(24px, 5vw, 42px);
      border: 1px solid rgba(226, 232, 240, .9);
      border-radius: 24px;
      background: rgba(255, 255, 255, .86);
      box-shadow: var(--shadow);
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 12px;
      color: var(--blue);
      font-size: .75rem;
      font-weight: 800;
      letter-spacing: .12em;
      text-transform: uppercase;
    }

    .eyebrow::before {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #22c55e;
      content: "";
    }

    h1 {
      margin: 0;
      font-size: clamp(2rem, 5vw, 3.2rem);
      line-height: 1.08;
      letter-spacing: -.045em;
    }

    .hero p {
      max-width: 650px;
      margin: 14px 0 0;
      color: var(--muted);
      font-size: 1rem;
      line-height: 1.7;
    }

    .workspace {
      overflow: hidden;
      border: 1px solid var(--line);
      border-radius: 20px;
      background: var(--surface);
      box-shadow: var(--shadow);
    }

    .workspace-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
      padding: 14px 18px;
      border-bottom: 1px solid var(--line);
      background: #fbfcfe;
    }

    .workspace-title {
      display: flex;
      align-items: center;
      gap: 10px;
      color: #334155;
      font-size: .9rem;
      font-weight: 700;
    }

    .status-dot {
      width: 9px;
      height: 9px;
      flex: 0 0 auto;
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 0 4px #dcfce7;
    }

    .template-link,
    .fallback-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      min-height: 40px;
      padding: 9px 13px;
      border: 1px solid #dbeafe;
      border-radius: 10px;
      color: #1d4ed8;
      background: #eff6ff;
      font-size: .82rem;
      font-weight: 700;
      text-decoration: none;
      transition: background .2s ease, transform .2s ease;
    }

    .template-link:hover,
    .fallback-link:hover {
      transform: translateY(-1px);
      background: #dbeafe;
    }

    .viewport {
      position: relative;
      min-height: 420px;
      height: min(76vh, 750px);
      background: #f1f5f9;
    }

    .workspace-frame {
      display: block;
      width: 100%;
      height: 100%;
      border: 0;
      background: #fff;
    }

    .loader {
      position: absolute;
      inset: 0;
      z-index: 1;
      display: grid;
      place-content: center;
      gap: 14px;
      color: var(--muted);
      background: #fff;
      text-align: center;
      font-size: .9rem;
    }

    .spinner {
      width: 38px;
      height: 38px;
      margin: 0 auto;
      border: 3px solid #dbeafe;
      border-top-color: var(--blue);
      border-radius: 50%;
      animation: spin .8s linear infinite;
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .floating-nav {
      position: fixed;
      z-index: 20;
      right: 16px;
      bottom: max(16px, env(safe-area-inset-bottom));
      left: 16px;
      display: flex;
      justify-content: center;
      gap: 8px;
      width: fit-content;
      max-width: calc(100% - 32px);
      margin: 0 auto;
      padding: 8px;
      border: 1px solid rgba(255, 255, 255, .16);
      border-radius: 18px;
      background: rgba(15, 23, 42, .94);
      box-shadow: 0 14px 40px rgba(15, 23, 42, .3);
      backdrop-filter: blur(14px);
    }

    .nav-link,
    .nav-button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      min-height: 42px;
      padding: 10px 14px;
      border: 0;
      border-radius: 12px;
      color: #f8fafc;
      background: transparent;
      font: inherit;
      font-size: .84rem;
      font-weight: 700;
      text-decoration: none;
      white-space: nowrap;
      cursor: pointer;
      transition: background .2s ease, transform .2s ease;
    }

    .nav-link:hover,
    .nav-button:hover {
      transform: translateY(-1px);
      background: rgba(255, 255, 255, .12);
    }

    .nav-button.primary { background: var(--blue); }
    .nav-button.primary:hover { background: #1d4ed8; }

    .nav-link:focus-visible,
    .nav-button:focus-visible,
    .template-link:focus-visible,
    .fallback-link:focus-visible,
    .modal-close:focus-visible {
      outline: 3px solid #93c5fd;
      outline-offset: 3px;
    }

    .modal {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      background: rgba(2, 6, 23, .76);
      backdrop-filter: blur(8px);
    }

    .modal.is-open { display: flex; }

    .modal-card {
      display: flex;
      flex-direction: column;
      width: min(100%, 980px);
      height: min(90vh, 820px);
      overflow: hidden;
      border: 1px solid rgba(255, 255, 255, .14);
      border-radius: 20px;
      background: #0b1220;
      box-shadow: 0 24px 80px rgba(0, 0, 0, .45);
      animation: modal-in .22s ease-out;
    }

    @keyframes modal-in {
      from { opacity: 0; transform: translateY(10px) scale(.99); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      min-height: 58px;
      padding: 10px 16px 10px 20px;
      border-bottom: 1px solid #263244;
      color: #e2e8f0;
      background: #111b2b;
    }

    .modal-heading {
      margin: 0;
      font-size: .9rem;
      font-weight: 750;
    }

    .modal-close {
      display: grid;
      width: 38px;
      height: 38px;
      place-items: center;
      border: 0;
      border-radius: 10px;
      color: #e2e8f0;
      background: transparent;
      font-size: 1.6rem;
      cursor: pointer;
    }

    .modal-close:hover { background: rgba(255, 255, 255, .1); }

    .modal-frame {
      flex: 1;
      width: 100%;
      min-height: 0;
      border: 0;
      background: #fff;
    }

    .modal-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      padding: 12px 16px;
      border-top: 1px solid #263244;
      color: #cbd5e1;
      background: #111b2b;
      font-size: .8rem;
    }

    .modal-footer a { color: #93c5fd; }

    @media (max-width: 560px) {
      .page { margin-top: 20px; }
      .workspace-header { align-items: flex-start; }
      .viewport { min-height: 360px; height: 68vh; }
      .floating-nav {
        right: 10px;
        left: 10px;
        max-width: calc(100% - 20px);
        gap: 2px;
        padding: 6px;
      }
      .nav-link,
      .nav-button {
        min-height: 40px;
        padding: 9px 10px;
        font-size: .76rem;
      }
      .nav-icon { display: none; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>
  <main class="page">
    <section class="hero" aria-labelledby="page-title">
      <div class="eyebrow">DeBeatz digital workspace</div>
      <h1 id="page-title">Your workspace, all in one place.</h1>
      <p>
        Explore the workspace and discover updates, tools, and resources.
        Use the controls below to open a destination or view it in a new tab.
      </p>
    </section>

    <section class="workspace" aria-label="Embedded workspace">
      <header class="workspace-header">
        <div class="workspace-title">
          <span class="status-dot" aria-hidden="true"></span>
          <span>Workspace view · Work and collaborate on docs</span>
        </div>
        <a
          class="template-link"
          href="https://appdategh1.blogspot.com/2024/05/tech-business-tools-and-ideas-for.html"
          target="_blank"
          rel="noopener noreferrer"
        >
          View templates &amp; edit <span aria-hidden="true">↗</span>
        </a>
      </header>

      <div class="viewport">
        <div class="loader" id="workspace-loader" role="status">
          <span class="spinner" aria-hidden="true"></span>
          <span>Loading workspace…</span>
        </div>
        <iframe
          class="workspace-frame"
          src="https://debeatzgh1.github.io/Home-/"
          title="DeBeatz workspace"
          loading="lazy"
          referrerpolicy="strict-origin-when-cross-origin"
          onload="document.getElementById('workspace-loader').hidden = true"
        ></iframe>
      </div>
    </section>
  </main>

  <nav class="floating-nav" aria-label="Quick links">
    <a class="nav-link" href="https://debeatzgh1.github.io/E-Hub-/" target="_blank" rel="noopener noreferrer">
      <span class="nav-icon" aria-hidden="true">🎧</span> E-Hub
    </a>
    <a class="nav-link" href="https://debeatzgh1.github.io/posts/" target="_blank" rel="noopener noreferrer">
      <span class="nav-icon" aria-hidden="true">📌</span> Feed
    </a>
    <a class="nav-link" href="https://debeatzgh1.github.io/-/" target="_blank" rel="noopener noreferrer">
      <span class="nav-icon" aria-hidden="true">💡</span> Ideas
    </a>
    <button class="nav-button" type="button" data-open-modal="portfolio">
      Portfolio
    </button>
    <button class="nav-button primary" type="button" data-open-modal="faq">
      FAQs
    </button>
  </nav>

  <div
    class="modal"
    id="content-modal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modal-heading"
    aria-hidden="true"
  >
    <section class="modal-card">
      <header class="modal-header">
        <h2 class="modal-heading" id="modal-heading">Loading…</h2>
        <button class="modal-close" type="button" aria-label="Close dialog">&times;</button>
      </header>
      <iframe
        class="modal-frame"
        id="modal-frame"
        title="Selected DeBeatz page"
        loading="lazy"
        referrerpolicy="strict-origin-when-cross-origin"
      ></iframe>
      <footer class="modal-footer">
        <span>If the page doesn’t load here, open it in a new tab.</span>
        <a id="modal-fallback" href="#" target="_blank" rel="noopener noreferrer">Open page ↗</a>
      </footer>
    </section>
  </div>

  <script>
    (() => {
      const modal = document.getElementById("content-modal");
      const frame = document.getElementById("modal-frame");
      const heading = document.getElementById("modal-heading");
      const fallback = document.getElementById("modal-fallback");
      const closeButton = modal.querySelector(".modal-close");
      let previousFocus = null;

      const destinations = {
        portfolio: {
          title: "DeBeatz portfolio",
          url: "https://debeatzgh1.github.io/debeatzgh/"
        },
        faq: {
          title: "Portal & FAQs",
          url: "https://debeatzgh1.github.io/ai-chat/"
        }
      };

      function openModal(key) {
        const destination = destinations[key];
        if (!destination) return;

        previousFocus = document.activeElement;
        heading.textContent = destination.title;
        frame.src = destination.url;
        fallback.href = destination.url;
        modal.classList.add("is-open");
        modal.setAttribute("aria-hidden", "false");
        document.body.style.overflow = "hidden";
        closeButton.focus();
      }

      function closeModal() {
        modal.classList.remove("is-open");
        modal.setAttribute("aria-hidden", "true");
        frame.src = "about:blank";
        document.body.style.overflow = "";
        if (previousFocus) previousFocus.focus();
      }

      document.querySelectorAll("[data-open-modal]").forEach((button) => {
        button.addEventListener("click", () => openModal(button.dataset.openModal));
      });

      closeButton.addEventListener("click", closeModal);

      modal.addEventListener("click", (event) => {
        if (event.target === modal) closeModal();
      });

      document.addEventListener("keydown", (event) => {
        if (event.key === "Escape" && modal.classList.contains("is-open")) {
          closeModal();
        }
      });
    })();
  </script>
</body>
</html>
