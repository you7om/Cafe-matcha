<template>
  <div class="min-h-screen bg-white">
    <header class="bg-white py-5 border-b border-gray-100 relative z-50 shadow-sm">
      <nav class="flex items-center justify-between w-full px-4 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto">
        <!-- Logo -->
        <a href="/">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 140 56" class="h-11 w-auto" aria-label="Moku">
            <circle cx="28" cy="28" r="21" fill="#14357A" />
            <path d="M14,28 C18,21 23,35 28,28 C33,21 38,35 42,28" fill="none" stroke="white" stroke-width="2.4" stroke-linecap="round"/>
            <text x="64" y="28" dominant-baseline="middle" font-family="'Playfair Display', Georgia, serif" font-size="24" font-style="italic" letter-spacing="0.4" fill="#14357A">Moku</text>
          </svg>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-10 lg:gap-12">
          <ul class="flex items-center gap-5 lg:gap-6 list-none">
            <li><a href="/#uber-uns" class="nav-link">Über uns</a></li>
            <li><a href="/#getraenke" class="nav-link">Getränke</a></li>
            <li><a href="/#karte" class="nav-link">Karte</a></li>
            <li><a href="/#aktuelles" class="nav-link">Aktuelles</a></li>
          </ul>
          <a href="/#besuch" class="btn-outline tracking-wide">Kontakt</a>
        </div>

        <!-- Hamburger -->
        <button class="md:hidden text-primary-blue p-2" @click="menuOpen = !menuOpen" aria-label="Menü">
          <svg v-if="!menuOpen" xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="menuOpen" class="md:hidden bg-white border-t border-gray-100 mt-4">
        <ul class="list-none flex flex-col px-6 py-6 gap-0">
          <li v-for="link in navLinks" :key="link.href">
            <a :href="link.href" class="mobile-nav-link" @click="menuOpen = false">
              {{ link.label }}
            </a>
          </li>
          <li class="pt-6">
            <a href="/#besuch" class="btn-primary tracking-wide" @click="menuOpen = false">Besuch uns</a>
          </li>
        </ul>
      </div>
    </header>

    <main>
      <slot />
    </main>

    <TheFooter />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TheFooter from "~/components/TheFooter.vue";

const menuOpen = ref(false)

const navLinks = [
  { href: '/#uber-uns', label: 'Über uns' },
  { href: '/#getraenke', label: 'Getränke' },
  { href: '/#karte', label: 'Karte' },
  { href: '/#aktuelles', label: 'Aktuelles' },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.nav-link {
  @apply text-primary-blue/80 text-sm font-medium tracking-wide hover:text-primary-blue transition-colors;
}

.mobile-nav-link {
  @apply block text-primary-blue text-lg font-light py-5 border-b border-gray-100 hover:opacity-70 transition-opacity;
  font-family: 'Playfair Display', serif;
}
</style>
