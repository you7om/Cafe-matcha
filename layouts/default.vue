<template>
  <div class="min-h-screen bg-white">
    <header class="bg-white py-4">
      <nav class="flex items-center justify-between w-3/4 2xl:w-3/5 mx-auto">
        <!-- Logo -->
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 140 56" class="h-10 w-auto" aria-label="Moku">
          <circle cx="28" cy="28" r="21" fill="#14357A" />
          <!-- Wellenlinie -->
          <path d="M14,28 C18,21 23,35 28,28 C33,21 38,35 42,28" fill="none" stroke="white" stroke-width="2.4" stroke-linecap="round"/>
          <text x="64" y="28" dominant-baseline="middle" font-family="'Playfair Display', Georgia, serif" font-size="24" font-style="italic" fill="#14357A">Moku</text>
        </svg>

        <!-- Nav Links + CTA (versteckt auf Mobile) -->
        <div class="hidden md:flex items-center gap-6 lg:gap-8">
          <ul class="flex items-center gap-6 lg:gap-8 list-none">
            <li>
              <a href="/#uber-uns" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Über uns
              </a>
            </li>
            <li>
              <a href="/#matcha" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Matcha
              </a>
            </li>
            <li>
              <a href="/#getraenke" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Getränke
              </a>
            </li>
            <li>
              <a href="/#aktuelles" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Aktuelles
              </a>
            </li>
          </ul>

          <a href="/#besuch" class="btn-outline">
            Besuch uns
          </a>
        </div>

        <!-- Hamburger (nur Mobile) -->
        <button class="md:hidden text-primary-blue p-2">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </nav>
    </header>

    <main>
      <slot />
    </main>

    <TheFooter />
  </div>
</template>

<script setup>
import TheFooter from "~/components/TheFooter.vue";
</script>
