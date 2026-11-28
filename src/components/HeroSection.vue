
<template>
  <section id="home" class="hero">
    <div class="container hero-content">
      <!-- Professional Introduction -->
      <div class="hero-intro">
        <p class="eyebrow">Hello, I'm</p>

        <h1>Brandon Rehme</h1>

        <h2>Web &amp; Software Developer</h2>

        <p class="hero-description">
          I enjoy building practical applications, solving
          technical problems, and exploring new technologies.
          I'm passionate about creating solutions that make
          everyday processes more efficient.
        </p>

        <div class="hero-actions">
          <a href="#portfolio" class="btn btn-primary">
            View My Work
          </a>

          <a href="#contact" class="btn btn-secondary">
            Contact Me
          </a>
        </div>
      </div>

      <!-- Developer Visual -->
      <div class="hero-visual" aria-hidden="true">
        <div class="code-window">
          <div class="code-header">
            <div class="window-controls">
              <span class="window-dot red"></span>
              <span class="window-dot yellow"></span>
              <span class="window-dot green"></span>
            </div>

            <span class="file-name">developer.js</span>
          </div>

          <div class="code-body">
            <pre><code><span class="syntax-keyword">const</span> developer = {
  name: <span class="syntax-string">'Brandon Rehme'</span>,
  role: <span class="syntax-string">'Developer'</span>,
  interests: [
    <span class="syntax-string">'Web Development'</span>,
    <span class="syntax-string">'Information Technology'</span>,
    <span class="syntax-string">'Problem Solving'</span>
  ]
};</code></pre>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <a
      href="#about"
      class="scroll-indicator"
      aria-label="Scroll to About Me"
    >
      <span>Scroll to explore</span>

      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <path d="M12 5v14" />
        <path d="m19 12-7 7-7-7" />
      </svg>
    </a>
  </section>
</template>

<style scoped>
/* Hero Layout */

.hero {
  position: relative;
  min-height: calc(100svh - 72px);
  display: flex;
  align-items: center;
  padding-block: 80px 120px;
}

.hero-content {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  align-items: center;
  gap: 64px;
}

/* Professional Introduction */

.eyebrow {
  color: var(--color-accent);
  font-size: 1.125rem;
  font-weight: 600;
  margin-bottom: 12px;
}

.hero-intro h1 {
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -1.5px;
}

.hero-intro h2 {
  margin-top: 16px;
  color: var(--color-text-muted);
  font-size: clamp(1.25rem, 2.5vw, 2rem);
  font-weight: 400;
  line-height: 1.4;
}

.hero-description {
  max-width: 560px;
  margin-top: 24px;
  color: var(--color-text-muted);
  font-size: 1.1rem;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 32px;
}

/* Developer Visual */

.hero-visual {
  position: relative;
  min-width: 0;
}

.hero-visual::before {
  content: '';
  position: absolute;
  inset: -40px;
  background: radial-gradient(
    ellipse,
    rgba(56, 189, 248, 0.12),
    transparent 70%
  );
  pointer-events: none;
}

.code-window {
  position: relative;
  overflow: hidden;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
}

.code-header {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 16px 20px;
  border-bottom: 1px solid var(--color-border);
}

.window-controls {
  display: flex;
  gap: 8px;
}

.window-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.window-dot.red {
  background-color: #f87171;
}

.window-dot.yellow {
  background-color: #fbbf24;
}

.window-dot.green {
  background-color: #4ade80;
}

.file-name {
  color: var(--color-text-muted);
  font-family: monospace;
  font-size: 0.875rem;
}

.code-body {
  padding: 24px;
  overflow-x: auto;
}

.code-body pre {
  margin: 0;
}

.code-body code {
  color: #e2e8f0;
  font-family: Consolas, 'Courier New', monospace;
  font-size: clamp(0.75rem, 1.2vw, 0.95rem);
  line-height: 1.9;
}

.syntax-keyword {
  color: #c4b5fd;
}

.syntax-string {
  color: #86efac;
}

/* Scroll Indicator */

.scroll-indicator {
  position: absolute;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  color: var(--color-text-muted);
  font-size: 0.8rem;
  transition: color 0.2s ease;
}

.scroll-indicator:hover {
  color: var(--color-accent);
}

/* Tablet Layout */

@media (max-width: 1023px) {
  .hero-content {
    gap: 32px;
  }

  .code-body {
    padding: 20px;
  }
}

/* Mobile Layout */

@media (max-width: 767px) {
  .hero {
    min-height: auto;
    padding-block: 64px 100px;
  }

  .hero-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .hero-intro {
    text-align: center;
  }

  .hero-intro h1 {
    letter-spacing: -0.5px;
  }

  .hero-description {
    margin-inline: auto;
    font-size: 1rem;
  }

  .hero-actions {
    justify-content: center;
  }

  .hero-visual {
    width: 100%;
    max-width: 480px;
    margin-inline: auto;
  }

  .hero-visual::before {
    inset: -12px;
  }

  .code-body code {
    font-size: 0.8rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .scroll-indicator {
    transition: none;
  }
}
</style>
