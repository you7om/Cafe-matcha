<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="footer-top">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 140 56" class="h-9 w-auto" aria-label="Moku">
          <circle cx="28" cy="28" r="21" fill="white" />
          <path d="M14,28 C18,21 23,35 28,28 C33,21 38,35 42,28" fill="none" stroke="#14357A" stroke-width="2.4" stroke-linecap="round"/>
          <text x="64" y="28" dominant-baseline="middle" font-family="'Playfair Display', Georgia, serif" font-size="24" font-style="italic" fill="white">Moku</text>
        </svg>

        <nav class="footer-nav">
          <NuxtLink to="/uber-uns">Über uns</NuxtLink>
          <NuxtLink to="/karte">Karte</NuxtLink>
          <NuxtLink to="/galerie">Galerie</NuxtLink>
          <NuxtLink to="/aktuelles">Aktuelles</NuxtLink>
          <NuxtLink to="/kontakt">Kontakt</NuxtLink>
        </nav>
      </div>

      <div class="footer-bottom">
        <p class="footer-copy">© {{ new Date().getFullYear() }} Moku Café · Mondgasse 7, 01067 Dresden</p>
        <p class="footer-copy">Zeremonieller Matcha aus Uji und Nishio.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
</script>

<style scoped>
@reference "../assets/css/main.css";

.footer {
  @apply bg-primary-blue mt-16;
}

.footer-inner {
  @apply w-3/4 2xl:w-3/5 mx-auto py-12 md:py-16 flex flex-col gap-12;
}

.footer-top {
  @apply flex flex-col md:flex-row justify-between items-start md:items-center gap-8;
}

.footer-nav {
  @apply flex flex-wrap gap-6;
}

.footer-nav a {
  @apply text-white/70 text-sm font-medium hover:text-white transition-colors;
}

.footer-bottom {
  @apply border-t border-white/10 pt-8 flex flex-col md:flex-row justify-between gap-2;
}

.footer-copy {
  @apply text-white/40 text-sm;
}
</style>
