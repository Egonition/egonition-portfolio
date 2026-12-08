<script setup>
import SkillCard from './SkillCard.vue'
import { skillCategories } from '../data/skills'
const professionalSkills = [
  { title: 'Problem-Solving', description: 'Identifying technical issues and working through solutions in my projects and workplace.' },
  { title: 'Communication', description: 'Helping coworkers with technical issues and gathering feedback from application users.' },
  { title: 'Attention to Detail', description: 'Testing and debugging applications to improve reliability.' },
  { title: 'Independent Learning', description: 'Researching and learning new technologies as needed throughout development.' },
]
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
      <div class="professional-skills">
        <h2 class="section-title">Professional Skills</h2>
        <div class="skills-grid">
          <article v-for="skill in professionalSkills" :key="skill.title" class="professional-card">
            <h3>{{ skill.title }}</h3>
            <p>{{ skill.description }}</p>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.professional-skills { margin-top: 48px; }
.professional-skills h2 { margin-bottom: 24px; }
.professional-card { padding: 28px; background: var(--color-surface); border: 1px solid var(--color-border); border-radius: 12px; }
.professional-card p { margin-top: 12px; color: var(--color-text-muted); line-height: 1.7; }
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
