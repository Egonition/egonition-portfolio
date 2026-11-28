<script setup>
defineProps({
  category: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <article class="skill-card">
    <div class="skill-icon" aria-hidden="true">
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
      >
        <!-- Frontend -->
        <g v-if="category.icon === 'code'">
          <path d="m8 6-6 6 6 6" />
          <path d="m16 6 6 6-6 6" />
          <path d="m14 4-4 16" />
        </g>

        <!-- Backend -->
        <g v-else-if="category.icon === 'server'">
          <rect x="3" y="3" width="18" height="8" rx="2" />
          <rect x="3" y="13" width="18" height="8" rx="2" />
          <path d="M7 7h.01" />
          <path d="M7 17h.01" />
        </g>

        <!-- Database -->
        <g v-else-if="category.icon === 'database'">
          <ellipse cx="12" cy="5" rx="9" ry="3" />
          <path d="M3 5v14a9 3 0 0 0 18 0V5" />
          <path d="M3 12a9 3 0 0 0 18 0" />
        </g>

        <!-- Development Tools -->
        <g v-else-if="category.icon === 'terminal'">
          <rect x="3" y="3" width="18" height="18" rx="2" />
          <path d="m7 8 4 4-4 4" />
          <path d="M13 16h4" />
        </g>

        <!-- Information Technology -->
        <g v-else-if="category.icon === 'monitor'">
          <rect x="2" y="3" width="20" height="14" rx="2" />
          <path d="M12 17v4" />
          <path d="M8 21h8" />
        </g>

        <!-- AI and Automation -->
        <g v-else-if="category.icon === 'workflow'">
          <rect x="3" y="3" width="6" height="6" rx="1" />
          <rect x="15" y="15" width="6" height="6" rx="1" />
          <path d="M6 9v6a3 3 0 0 0 3 3h6" />
          <path d="M9 6h6a3 3 0 0 1 3 3v6" />
        </g>

        <!-- Fallback -->
        <g v-else>
          <circle cx="12" cy="12" r="9" />
          <path d="M12 8v8" />
          <path d="M8 12h8" />
        </g>
      </svg>
    </div>

    <h3>{{ category.title }}</h3>

    <ul class="skill-list">
      <li
        v-for="skill in category.skills"
        :key="skill"
        class="skill-tag"
      >
        {{ skill }}
      </li>
    </ul>
  </article>
</template>

<style scoped>
.skill-card {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 28px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  transition:
    border-color 0.2s ease,
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.skill-card:hover {
  transform: translateY(-4px);
  border-color: var(--color-accent);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.skill-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 52px;
  height: 52px;
  margin-bottom: 20px;
  background-color: rgba(56, 189, 248, 0.1);
  color: var(--color-accent);
  border-radius: 10px;
}

.skill-card h3 {
  margin-bottom: 20px;
  color: var(--color-text);
  font-size: 1.2rem;
  font-weight: 600;
  line-height: 1.4;
}

.skill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  list-style: none;
}

.skill-tag {
  max-width: 100%;
  padding: 6px 12px;
  background-color: var(--color-background);
  color: var(--color-text-muted);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  font-size: 0.85rem;
  overflow-wrap: anywhere;
}

@media (max-width: 767px) {
  .skill-card {
    padding: 24px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .skill-card {
    transition: none;
  }

  .skill-card:hover {
    transform: none;
  }
}
</style>
