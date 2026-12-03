
<script setup>
import AppNavigation from './components/AppNavigation.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import PortfolioSection from './components/PortfolioSection.vue'
import ResumeSection from './components/ResumeSection.vue'
import ContactSection from './components/ContactSection.vue'
import AppFooter from './components/AppFooter.vue'
</script>

<template>
  <a href="#main-content" class="skip-link">
    Skip to content
  </a>

  <AppNavigation />

  <main id="main-content">
    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <PortfolioSection />
    <ResumeSection />
    <ContactSection />
  </main>

  <AppFooter />
</template>
