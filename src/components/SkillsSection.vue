<script setup>
import SkillCard from './SkillCard.vue'
import { skillCategories } from '../data/skills'
</script>

<template>
  <section id="skills">
    <div class="container">
      <!-- Section Heading -->
      <div class="section-heading">
        <p class="section-eyebrow">What I Work With</p>

        <h2 class="section-title">Technical Skills</h2>

        <div class="section-divider"></div>

        <p class="section-description skills-description">
          Technologies and tools I've worked with throughout
          my education, personal projects, and hands-on
          technical experience.
        </p>
      </div>

      <!-- Skills Grid -->
      <div class="skills-grid">
        <SkillCard
          v-for="category in skillCategories"
          :key="category.id"
          :category="category"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-description {
  margin-top: 24px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
}

@media (max-width: 1023px) {
  .skills-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 767px) {
  .skills-grid {
    grid-template-columns: minmax(0, 1fr);
    gap: 20px;
  }
}
</style>
