<script setup>
defineProps({
  project: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="project-card">
    <div v-if="project.image" class="card-image">
      <img
        :src="project.image"
        :alt="project.imageAlt || project.title"
        loading="lazy"
      />
    </div>

    <div class="card-content">
      <p class="project-category">
        {{ project.category }}
        <span v-if="project.year">
          &middot; {{ project.year }}
        </span>
      </p>

      <h3>{{ project.title }}</h3>

      <p class="project-description">
        {{ project.description }}
      </p>

      <div
        v-if="project.learningOutcome"
        class="learning-outcome"
      >
        <h4>What I Learned</h4>
        <p>{{ project.learningOutcome }}</p>
      </div>

      <div v-if="project.professionalSkills" class="learning-outcome">
        <h4>Professional Skills Demonstrated</h4>
        <p>{{ project.professionalSkills }}</p>
      </div>

      <ul class="technology-list">
        <li
          v-for="technology in project.technologies"
          :key="technology"
        >
          {{ technology }}
        </li>
      </ul>

      <div class="card-actions">
        <a
          v-if="project.artifactUrl"
          :href="project.artifactUrl"
          class="btn btn-secondary"
          target="_blank"
          rel="noopener noreferrer"
        >
          View Artifact
          <span aria-hidden="true">&#8599;</span>
        </a>

        <a
          v-if="project.liveUrl"
          :href="project.liveUrl"
          class="btn btn-secondary"
          target="_blank"
          rel="noopener noreferrer"
        >
          Live Demo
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
      </div>
    </div>
  </article>
</template>

<style scoped>
.project-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  transition:
    border-color 0.2s ease,
    transform 0.2s ease;
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: var(--color-accent);
}

.card-image {
  aspect-ratio: 16 / 9;
  overflow: hidden;
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.card-content {
  display: flex;
  flex: 1;
  flex-direction: column;
  padding: 24px;
}

.project-category {
  margin-bottom: 12px;
  color: var(--color-accent);
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
}

.card-content h3 {
  margin-bottom: 12px;
  font-size: 1.25rem;
  line-height: 1.4;
}

.project-description,
.learning-outcome p {
  color: var(--color-text-muted);
  font-size: 0.95rem;
  line-height: 1.7;
}

.learning-outcome {
  margin-top: 20px;
}

.learning-outcome h4 {
  margin-bottom: 8px;
  font-size: 0.95rem;
}

.technology-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-block: 20px 24px;
  list-style: none;
}

.technology-list li {
  padding: 5px 10px;
  background-color: var(--color-surface);
  color: var(--color-text-muted);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  font-size: 0.8rem;
}

.card-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: auto;
}

.card-actions .btn {
  padding: 10px 16px;
  font-size: 0.85rem;
}

@media (prefers-reduced-motion: reduce) {
  .project-card {
    transition: none;
  }

  .project-card:hover {
    transform: none;
  }
}
</style>
