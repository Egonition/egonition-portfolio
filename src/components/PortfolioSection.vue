<script setup>
import FeaturedProject from './FeaturedProject.vue'
import ProjectCard from './ProjectCard.vue'

import {
  featuredProject,
  academicProjects,
} from '../data/projects'
</script>

<template>
  <section id="portfolio" class="section-alternate">
    <div class="container">
      <!-- Section Heading -->
      <div class="section-heading">
        <p class="section-eyebrow">Examples of My Work</p>

        <h2 class="section-title">Portfolio</h2>

        <div class="section-divider"></div>

        <p class="section-description portfolio-description">
          A collection of software development projects,
          technical accomplishments, and academic work
          demonstrating my skills and experience.
        </p>
      </div>

      <!-- Featured Capstone Project -->
      <FeaturedProject id="capstone" :project="featuredProject" />

      <!-- Academic Artifacts -->
      <div
        v-if="academicProjects.length"
        id="projects"
        class="academic-projects"
      >
        <div class="academic-heading">
          <h3>Academic Projects</h3>

          <p>
            Selected projects completed throughout my
            education that demonstrate my technical
            knowledge and practical problem-solving skills.
          </p>
        </div>

        <div class="projects-grid">
          <ProjectCard
            v-for="project in academicProjects"
            :key="project.id"
            :project="project"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
#capstone,
#projects {
  scroll-margin-top: 96px;
}

.portfolio-description {
  margin-top: 24px;
}

.academic-projects {
  margin-top: 64px;
}

.academic-heading {
  margin-bottom: 32px;
}

.academic-heading h3 {
  margin-bottom: 12px;
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 600;
}

.academic-heading p {
  max-width: 750px;
  color: var(--color-text-muted);
  line-height: 1.7;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

@media (max-width: 767px) {
  .academic-projects {
    margin-top: 48px;
  }

  .projects-grid {
    grid-template-columns: minmax(0, 1fr);
    gap: 20px;
  }
}
</style>
