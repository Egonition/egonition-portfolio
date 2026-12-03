<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const navigationLinks = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Capstone', href: '#capstone' },
  { label: 'Projects', href: '#projects' },
  { label: 'Resume', href: '#resume' },
  { label: 'Contact', href: '#contact' },
]

function toggleMenu() {
  menuOpen.value = !menuOpen.value
}

function closeMenu() {
  menuOpen.value = false
}
</script>

<template>
  <header class="site-header" @keydown.esc="closeMenu">
    <nav class="container navigation" aria-label="Main navigation">
      <a class="brand" href="#home" @click="closeMenu">
        Egonition<span>.</span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        :aria-label="menuOpen ? 'Close navigation' : 'Open navigation'"
        aria-controls="navigation-links"
        @click="toggleMenu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul
        id="navigation-links"
        class="navigation-links"
        :class="{ open: menuOpen }"
      >
        <li v-for="link in navigationLinks" :key="link.href">
          <a :href="link.href" @click="closeMenu">
            {{ link.label }}
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: var(--color-background);
  border-bottom: 1px solid var(--color-border);
}

.navigation {
  min-height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  color: var(--color-text);
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.brand span {
  color: var(--color-accent);
}

.navigation-links {
  display: flex;
  align-items: center;
  gap: 20px;
  list-style: none;
}

.navigation-links a {
  color: var(--color-text-muted);
  font-size: 0.95rem;
  font-weight: 500;
  transition: color 0.2s ease;
}

.navigation-links a:hover {
  color: var(--color-accent);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 5px;
  width: 44px;
  height: 44px;
  background: transparent;
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
}

.menu-toggle span {
  width: 22px;
  height: 2px;
  background-color: var(--color-text);
  border-radius: 2px;
}

@media (max-width: 899px) {
  .menu-toggle {
    display: flex;
  }

  .navigation-links {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    padding: 12px 16px;
    background-color: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
  }

  .navigation-links.open {
    display: flex;
  }

  .navigation-links a {
    display: block;
    padding: 12px 16px;
    border-radius: var(--border-radius);
  }

  .navigation-links a:hover {
    background-color: var(--color-background);
  }
}

@media (prefers-reduced-motion: reduce) {
  .navigation-links a {
    transition: none;
  }
}
</style>
