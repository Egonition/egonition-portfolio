<template>
  <section id="contact" aria-labelledby="contact-title">
    <div class="container">
      <h2 id="contact-title" class="section-title">Let's Connect</h2>
      <p class="section-description">
        I'm interested in opportunities in software development, information technology,
        and business automation. Feel free to reach out or explore my work on GitHub.
      </p>

      <div class="contact-grid">
        <article class="contact-card">
          <svg class="contact-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true">
            <rect x="3" y="5" width="18" height="14" rx="2" />
            <path d="m3 7 9 6 9-6" />
          </svg>
          <h3>Email</h3>
          <p>brandon@egonition.com</p>
          <a class="contact-button" href="mailto:brandon@egonition.com">Send Email</a>
        </article>

        <article class="contact-card">
          <svg class="contact-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M9 19c-4.3 1.3-4.3-2.2-6-2.7m12 5v-3.4c0-1 .1-1.4-.5-2 3.3-.4 6.8-1.6 6.8-7.4a5.8 5.8 0 0 0-1.6-4 5.4 5.4 0 0 0-.2-4s-1.3-.4-4.2 1.6a14.5 14.5 0 0 0-7.6 0C4.8.1 3.5.5 3.5.5a5.4 5.4 0 0 0-.2 4 5.8 5.8 0 0 0-1.6 4c0 5.8 3.5 7 6.8 7.4-.6.6-.6 1.2-.5 2v3.4" transform="translate(1 1) scale(.92)" />
          </svg>
          <h3>GitHub</h3>
          <p>github.com/Egonition</p>
          <a class="contact-button" href="https://github.com/Egonition" target="_blank" rel="noopener noreferrer">View Profile</a>
        </article>
      </div>

      <p class="contact-location">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true">
          <path d="M20 10c0 6-8 11-8 11S4 16 4 10a8 8 0 1 1 16 0Z" />
          <circle cx="12" cy="10" r="2.5" />
        </svg>
        Based in Manitowoc, Wisconsin
      </p>
    </div>
  </section>
</template>

<style scoped>
#contact {
  scroll-margin-top: 88px;
}

.contact-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  margin-top: 32px;
}

.contact-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 32px 20px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  text-align: center;
}

.contact-icon {
  width: 36px;
  height: 36px;
  color: var(--color-accent);
}

.contact-card h3 {
  color: var(--color-text);
  font-size: 1.25rem;
}

.contact-card p {
  color: var(--color-text-muted);
  overflow-wrap: anywhere;
}

.contact-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 44px;
  padding: 10px 20px;
  margin-top: auto;
  background-color: var(--color-accent);
  color: var(--color-background);
  border-radius: var(--border-radius);
  font-weight: 600;
  text-decoration: none;
}

.contact-button:hover {
  background-color: var(--color-accent-hover);
}

.contact-button:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px;
}

.contact-location {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 24px;
  color: var(--color-text-muted);
  text-align: center;
}

.contact-location svg {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

@media (max-width: 767px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
}
</style>
