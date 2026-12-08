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
          <h4>Lakeshore College — 1290 North Ave, Cleveland, WI 53015</h4>
          <div class="education-credential">
            <p>Associate Degree in Applied Science – Information Technology Web and Software Developer</p>
            <p class="resume-date">January 2024 – Expected December 2026</p>
          </div>
          <div class="education-credential">
            <p>Information Technology Web Development Specialist – Technical Diploma</p>
            <p class="resume-date">Completed May 2026</p>
          </div>
          <div class="resume-entry honors-section">
            <h3>Honors &amp; Awards</h3>
            <div class="honor-item">
              <h4>Presidential Honors (4.0 GPA)</h4>
              <p>Spring 2026, Fall 2025, Spring 2025, Spring 2024</p>
            </div>
            <div class="honor-item">
              <h4>Dean's List</h4>
              <p>Fall 2024</p>
            </div>
          </div>
        </article>
        <article class="resume-card">
          <h3>Professional Experience</h3>
          <h4>Pizza Garden — 301 N 8th St, Manitowoc, WI 54220</h4>
          <p>Delivery Driver</p>
          <p class="resume-date">November 2023 – Present</p>
          <ul class="resume-duties">
              <li>Troubleshoot POS system issues to minimize disruptions to daily operations.</li>
              <li>Assist coworkers and management with technical issues.</li>
              <li>Communicate with customers and coworkers to ensure accurate and timely service.</li>
            </ul>
          <div class="resume-entry">
            <h4>The Cawley Company — 1544 N 8th St, Manitowoc, WI 54220</h4>
            <p>Production Worker</p>
            <p class="resume-date">July 2022 – October 2023</p>
            <ul class="resume-duties">
              <li>Operated laser engraving equipment to produce customized products.</li>
              <li>Assembled and packaged customer orders.</li>
              <li>Maintained product quality and attention to detail.</li>
            </ul>
          </div>
          <div class="resume-entry">
            <h4>Felician Village — 1635 S 21st St, Manitowoc, WI 54220</h4>
            <p>Environmental Services Housekeeper</p>
            <p class="resume-date">August 2017 – November 2021</p>
            <ul class="resume-duties">
              <li>Maintained facility cleanliness and sanitation.</li>
              <li>Followed established safety and sanitation procedures.</li>
              <li>Communicated with residents and staff.</li>
            </ul>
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
.resume-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 24px; margin-top: 40px; align-items: start; }
.resume-card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--border-radius, 8px); padding: 28px; }
.resume-card h3 { color: var(--color-accent); font-size: 1.35rem; margin: 0 0 20px; }
.resume-card h4 { font-size: 1.05rem; margin: 0 0 6px; }
.resume-card p { color: var(--color-text-muted); line-height: 1.6; margin: 0 0 6px; }
.resume-card .resume-date { font-size: .875rem; }
.resume-duties { list-style: disc; padding-left: 1.25rem; margin: 8px 0 0; color: var(--color-text-muted); line-height: 1.6; }
.resume-duties li + li { margin-top: 4px; }
.resume-entry { border-top: 1px solid var(--color-border); margin-top: 16px; padding-top: 16px; }
.education-credential { margin-top: 14px; }
.education-credential p { margin-bottom: 4px; }
.education-credential .resume-date { color: var(--color-accent); }
.honors-section { margin-top: 24px; padding-top: 20px; }
.honors-section h3 { margin-bottom: 16px; }
.honor-item + .honor-item { margin-top: 14px; }
@media (max-width: 767px) { .resume-section { padding: 56px 0; } .resume-grid { grid-template-columns: minmax(0, 1fr); } .resume-card { padding: 22px; } }
</style>
