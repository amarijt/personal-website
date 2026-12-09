<svelte:head>
  <meta name="color-scheme" content="light" />
</svelte:head>

<div class="site-shell">
  <header class="site-header">
    <a class="wordmark" href="#top" aria-label="amarijt, back to top">
      <span class="wordmark-symbol" aria-hidden="true">*</span> amarijt<span class="wordmark-dot">.</span>
    </a>
    <nav aria-label="Main navigation">
      <a href="#projects">Projects</a>
      <a href="#about">About</a>
      <a class="nav-github" href="https://github.com/amarijt">GitHub <span aria-hidden="true">↗</span></a>
    </nav>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <div class="hero-copy">
        <p class="eyebrow"><span class="status-dot"></span> A LITTLE CORNER OF THE INTERNET</p>
        <h1 id="hero-title">Making things.<br /><span>Making them matter.</span></h1>
        <p class="hero-description">
          A home for the projects, experiments, and ideas I’m building along the way.
        </p>
        <div class="hero-actions">
          <a class="button button-dark" href="#projects">Explore my work <span aria-hidden="true">↘</span></a>
          <a class="text-link" href="#about">A bit about me <span aria-hidden="true">→</span></a>
        </div>
      </div>
      <div class="hero-art" aria-hidden="true">
        <div class="orbit orbit-one"></div>
        <div class="orbit orbit-two"></div>
        <div class="art-center"><span>✳</span></div>
        <span class="art-label art-label-top">IDEAS IN MOTION</span>
        <span class="art-label art-label-bottom">EST. RIGHT NOW</span>
        <span class="art-spark art-spark-one">✦</span>
        <span class="art-spark art-spark-two">✳</span>
      </div>
    </section>

    <section class="projects section" id="projects" aria-labelledby="projects-title">
      <div class="section-heading">
        <div>
          <p class="eyebrow"><span class="section-number">01 /</span> THE GOOD STUFF</p>
          <h2 id="projects-title">Selected projects<span class="heading-dot">.</span></h2>
        </div>
        <p>A collection of things made, learned, and shared.</p>
      </div>
      <div class="project-placeholder">
        <div class="placeholder-icon" aria-hidden="true">↗</div>
        <div>
          <p class="placeholder-kicker">COMING SOON</p>
          <h3>Good things are in the works.</h3>
          <p>This space is ready for projects, stories, and the details behind them.</p>
        </div>
        <a class="project-link" href="https://github.com/amarijt">Find me on GitHub <span aria-hidden="true">↗</span></a>
      </div>
    </section>

    <section class="about section" id="about" aria-labelledby="about-title">
      <div>
        <p class="eyebrow"><span class="section-number">02 /</span> THE PERSON BEHIND IT</p>
        <h2 id="about-title">A little about me<span class="heading-dot">.</span></h2>
      </div>
      <div class="about-copy">
        <p>This is a space to share what I’m working on and the things I learn along the way.</p>
        <p class="about-note">More about me coming soon. In the meantime, you can find my code on GitHub.</p>
        <a class="text-link" href="https://github.com/amarijt">Visit my GitHub <span aria-hidden="true">↗</span></a>
      </div>
    </section>
  </main>

  <footer>
    <a class="wordmark footer-mark" href="#top"><span class="wordmark-symbol" aria-hidden="true">*</span> amarijt<span class="wordmark-dot">.</span></a>
    <p>Made for sharing what’s next.</p>
    <a href="#top">Back to top <span aria-hidden="true">↑</span></a>
  </footer>
</div>
