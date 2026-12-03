<template>
  <section id="resume" class="resume-section">
    <div class="container">
      <div class="section-heading">
        <p class="section-eyebrow">Qualifications</p>
        <h2 class="section-title">Resume</h2>
        <div class="section-divider"></div>
        <p class="section-description">My education, academic achievements, and professional experience.</p>
        <a class="resume-download" href="/documents/brandon-rehme-resume.pdf" download>
          Download Resume (PDF)
        </a>
      </div>
      <div class="resume-grid">
        <article class="resume-card">
          <h3>Education</h3>
          <h4>Lakeshore College</h4>
          <p>Associate Degree in Web and Software Development</p>
          <p class="resume-date">January 2024 – Expected December 2026</p>
          <div class="resume-entry">
            <h4>Presidential Honors</h4>
            <p>Four semesters with a 4.0 GPA</p>
          </div>
          <div class="resume-entry">
            <h4>Dean's List</h4>
            <p>Every completed fall and spring semester</p>
          </div>
        </article>
        <article class="resume-card">
          <h3>Professional Experience</h3>
          <h4>Pizza Garden</h4>
          <p>Delivery Driver</p>
          <p class="resume-date">November 2023 – Present</p>
          <p>Assist with POS troubleshooting and daily restaurant operations.</p>
          <div class="resume-entry">
            <h4>Cawley Company</h4>
            <p>Production Worker</p>
            <p class="resume-date">July 2022 – October 2023</p>
          </div>
          <div class="resume-entry">
            <h4>Felician Village</h4>
            <p>Environmental Services Housekeeper</p>
            <p class="resume-date">August 2017 – November 2021</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.resume-section { padding: 80px 0; scroll-margin-top: 88px; }
.resume-download { display: inline-block; margin-top: 24px; padding: 12px 22px; border-radius: var(--border-radius, 8px); background: var(--color-accent); color: var(--color-background); font-weight: 600; text-decoration: none; }
.resume-download:hover { background: #7dd3fc; }
.resume-download:focus-visible { outline: 2px solid var(--color-text); outline-offset: 4px; }
.resume-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 24px; margin-top: 40px; }
.resume-card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--border-radius, 8px); padding: 28px; }
.resume-card h3 { color: var(--color-accent); font-size: 1.35rem; margin: 0 0 20px; }
.resume-card h4 { font-size: 1.05rem; margin: 0 0 6px; }
.resume-card p { color: var(--color-text-muted); line-height: 1.6; margin: 0 0 6px; }
.resume-card .resume-date { font-size: .875rem; }
.resume-entry { border-top: 1px solid var(--color-border); margin-top: 16px; padding-top: 16px; }
@media (max-width: 767px) { .resume-section { padding: 56px 0; } .resume-grid { grid-template-columns: minmax(0, 1fr); } .resume-card { padding: 22px; } }
</style>
