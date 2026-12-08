<script setup>
defineProps({
  project: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="featured-project">
    <!-- Project Screenshot -->
    <div class="project-image">
      <img
        :src="project.image"
        :alt="project.imageAlt"
        loading="lazy"
      />
    </div>

    <!-- Project Information -->
    <div class="project-content">
      <p class="project-label">
        Featured Project &middot;
        {{ project.category }} &middot;
        {{ project.year }}
      </p>

      <h3>{{ project.title }}</h3>

      <p class="project-description">
        {{ project.description }}
      </p>

      <div class="project-objective">
        <h4>Project Objective</h4>
        <p>{{ project.objective }}</p>
      </div>

      <div class="project-features">
        <h4>Key Features</h4>

        <ul>
          <li
            v-for="feature in project.features"
            :key="feature"
          >
            {{ feature }}
          </li>
        </ul>
      </div>

      <div v-if="project.professionalSkills" class="project-objective">
        <h4>Professional Skills Demonstrated</h4>
        <p>{{ project.professionalSkills }}</p>
      </div>

      <div class="project-technologies">
        <h4>Technologies Used</h4>

        <ul class="technology-list">
          <li
            v-for="technology in project.technologies"
            :key="technology"
          >
            {{ technology }}
          </li>
        </ul>
      </div>

      <div class="project-actions">
        <a
          v-if="project.liveUrl"
          :href="project.liveUrl"
          class="btn btn-primary"
          target="_blank"
          rel="noopener noreferrer"
        >
          Live Application
          <span aria-hidden="true">&#8599;</span>
        </a>

        <a
          v-if="project.repositoryUrl"
          :href="project.repositoryUrl"
          class="btn btn-secondary"
          target="_blank"
          rel="noopener noreferrer"
        >
          Source Code
          <span aria-hidden="true">&#8599;</span>
        </a>

        <a
          v-if="project.documentationUrl"
          :href="project.documentationUrl"
          class="btn btn-secondary"
          target="_blank"
          rel="noopener noreferrer"
        >
          Documentation
          <span aria-hidden="true">&#8599;</span>
        </a>
      </div>
    </div>
  </article>
</template>

<style scoped>
.featured-project {
  overflow: hidden;
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 12px;
}

.project-image {
  padding: 24px;
  background-color: #111c30;
  border-bottom: 1px solid var(--color-border);
}

.project-image img {
  width: 100%;
  max-height: 560px;
  object-fit: contain;
  border-radius: 8px;
}

.project-content {
  padding: 32px;
}

.project-label {
  margin-bottom: 12px;
  color: var(--color-accent);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.project-content h3 {
  margin-bottom: 16px;
  font-size: clamp(1.5rem, 3vw, 2rem);
  line-height: 1.3;
}

.project-description,
.project-objective p {
  color: var(--color-text-muted);
  line-height: 1.8;
}

.project-objective,
.project-features,
.project-technologies {
  margin-top: 28px;
}

.project-content h4 {
  margin-bottom: 12px;
  font-size: 1.1rem;
  font-weight: 600;
}

.project-features ul {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px 24px;
  list-style: none;
}

.project-features li {
  display: flex;
  align-items: baseline;
  gap: 10px;
  color: var(--color-text-muted);
}

.project-features li::before {
  content: '\2713';
  flex-shrink: 0;
  color: var(--color-accent);
  font-weight: 600;
}

.technology-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  list-style: none;
}

.technology-list li {
  padding: 6px 12px;
  background-color: var(--color-surface);
  color: var(--color-text-muted);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  font-size: 0.85rem;
}

.project-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 32px;
}

@media (max-width: 767px) {
  .project-image {
    padding: 12px;
  }

  .project-content {
    padding: 24px;
  }

  .project-features ul {
    grid-template-columns: 1fr;
  }

  .project-actions {
    flex-direction: column;
  }
}
</style>
