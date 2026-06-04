<template>
  <div class="min-h-screen bg-white">
    <header class="bg-white py-4">
      <nav class="flex items-center justify-between w-3/4 mx-auto">
        <!-- Logo -->
        <div class="border-2 border-primary-blue w-14 h-14 relative shrink-0">
          <div class="absolute top-1.5 left-1.5 w-2.5 h-2.5 bg-primary-blue rounded-full flex items-center justify-center">
            <div class="w-px h-2 bg-white"></div>
          </div>
          <span class="absolute bottom-1 right-1 text-primary-blue font-bold text-[8px] tracking-wide leading-none">KOSMOS</span>
        </div>

        <!-- Nav Links + CTA (versteckt auf Mobile) -->
        <div class="hidden md:flex items-center gap-6 lg:gap-8">
          <ul class="flex items-center gap-6 lg:gap-8 list-none">
            <li>
              <NuxtLink to="/uber-uns" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Über uns
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/karte" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Karte
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/galerie" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Galerie
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/aktuelles" class="text-primary-blue text-sm font-medium hover:opacity-70 transition-opacity">
                Aktuelles
              </NuxtLink>
            </li>
          </ul>

          <NuxtLink to="/kontakt" class="btn-outline">
            Kontakt
          </NuxtLink>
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
  </div>
</template>
