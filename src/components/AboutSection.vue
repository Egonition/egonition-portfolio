<script setup>
const interests = [
  'Software Development',
  'Information Technology',
  'Database Management',
  'Network Administration',
  'Cybersecurity',
  'AI & Business Automation',
]
</script>

<template>
  <section id="about" class="section-alternate">
    <div class="container">
      <!-- Section Heading -->
      <div class="section-heading">
        <p class="section-eyebrow">Get to Know Me</p>
        <h2 class="section-title">About Me</h2>
        <div class="section-divider"></div>
      </div>

      <div class="about-content">
        <!-- Professional Background -->
        <div class="about-background">
          <h3>My Background</h3>

          <p>
            I'm a Web and Software Development student at
            Lakeshore College, completing my associate degree
            in December 2026. I have a strong interest in
            software development, information technology,
            and finding practical solutions to everyday problems.
          </p>

          <p>
            Throughout my education, I've gained hands-on
            experience developing web applications, designing
            databases, implementing user authentication,
            and deploying applications to live hosting
            environments.
          </p>

          <p>
            Outside of my coursework, I enjoy troubleshooting
            technical issues and helping others with technology.
            My experience resolving workplace technology
            problems has strengthened my problem-solving
            skills and encouraged me to continue learning
            beyond the classroom.
          </p>

          <h3>My Career Goals</h3>

          <p>
            My goal is to continue developing my skills in
            software development and information technology.
            I'm particularly interested in building applications,
            supporting technology systems, and identifying
            opportunities to improve business operations
            through automation and technology.
          </p>
        </div>

        <!-- Education and Interests -->
        <div class="about-details">
          <article class="about-card">
            <div class="card-heading">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="28"
                height="28"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <path d="m22 10-10-5L2 10l10 5 10-5Z" />
                <path d="M6 12v5c3 3 9 3 12 0v-5" />
                <path d="M22 10v6" />
              </svg>

              <h3>Education</h3>
            </div>

            <h4>Lakeshore College</h4>

            <p>Associate Degree</p>
            <p>Web and Software Development</p>

            <p class="education-date">
              Expected graduation: December 2026
            </p>
          </article>

          <article class="about-card">
            <div class="card-heading">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="28"
                height="28"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <rect
                  x="3"
                  y="7"
                  width="18"
                  height="14"
                  rx="2"
                />
                <path d="M8 7V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2" />
                <path d="M3 13h18" />
              </svg>

              <h3>Professional Interests</h3>
            </div>

            <ul class="interest-list">
              <li
                v-for="interest in interests"
                :key="interest"
              >
                {{ interest }}
              </li>
            </ul>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* About Layout */

.about-content {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  align-items: start;
  gap: 64px;
}

/* Professional Background */

.about-background h3 {
  margin-bottom: 16px;
  color: var(--color-text);
  font-size: 1.5rem;
  font-weight: 600;
}

.about-background p {
  margin-bottom: 20px;
  color: var(--color-text-muted);
  font-size: 1rem;
  line-height: 1.8;
}

.about-background h3:not(:first-child) {
  margin-top: 32px;
}

.about-background p:last-child {
  margin-bottom: 0;
}

/* Education and Interests */

.about-details {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.about-card {
  padding: 28px;
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 12px;
}

.card-heading {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.card-heading svg {
  flex-shrink: 0;
  color: var(--color-accent);
}

.card-heading h3 {
  font-size: 1.25rem;
  font-weight: 600;
}

.about-card h4 {
  margin-bottom: 8px;
  color: var(--color-text);
  font-size: 1.1rem;
  font-weight: 600;
}

.about-card p {
  color: var(--color-text-muted);
  line-height: 1.8;
}

.about-card .education-date {
  margin-top: 16px;
  color: var(--color-accent);
  font-size: 0.9rem;
  font-weight: 500;
}

/* Professional Interests */

.interest-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  list-style: none;
}

.interest-list li {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--color-text-muted);
}

.interest-list li::before {
  content: '';
  flex-shrink: 0;
  width: 6px;
  height: 6px;
  background-color: var(--color-accent);
  border-radius: 50%;
}

/* Tablet Layout */

@media (max-width: 1023px) {
  .about-content {
    gap: 32px;
  }

  .about-card {
    padding: 24px;
  }
}

/* Mobile Layout */

@media (max-width: 767px) {
  .about-content {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .about-background h3 {
    font-size: 1.25rem;
  }

  .about-card {
    padding: 20px;
  }
}
</style>
