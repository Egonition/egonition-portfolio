<script setup>
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="site-footer">
    <div class="container footer-content">
      <p>
        &copy; {{ currentYear }} Brandon Rehme. All rights reserved.
      </p>

      <a href="#home" class="back-to-top">
        Back to top &uarr;
      </a>
    </div>
  </footer>
</template>

<style scoped>
.site-footer {
  padding-block: 24px;
  background-color: var(--color-background);
  border-top: 1px solid var(--color-border);
}

.footer-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.footer-content p {
  color: var(--color-text-muted);
  font-size: 0.875rem;
}

.back-to-top {
  color: var(--color-accent);
  font-size: 0.875rem;
}

.back-to-top:hover {
  color: var(--color-accent-hover);
}

@media (max-width: 767px) {
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
}
</style>
