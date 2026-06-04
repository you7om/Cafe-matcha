<template>
  <section class="bg-white flex flex-row justify-between gap-12 items-stretch w-3/4 mx-auto pt-10">

    <!-- Mitte: Text -->
    <div class="flex flex-col px-8 py-12 md:px-0 md:py-20">
      <div class="flex flex-col justify-around w-full max-w-lg h-full">
        <p class="text-primary-blue text-xs tracking-widest uppercase mb-4 md:mb-6">
          Café · Cà Phê · Specialty Coffee — Obergraben 10, Dresden
        </p>

        <h1 class="text-primary-blue text-5xl md:text-6xl lg:text-7xl font-light leading-tight
        mb-4 md:mb-6" style="font-family: 'Playfair Display', serif;">
          <em class="font-normal italic">Kosmos</em> Caphê
        </h1>

        <p class="text-gray-700 text-lg leading-relaxed mb-6 md:mb-8">
          Vietnamesischer Drip-Kaffee, Espresso Yuzu, Matcha — und Getränke,
          die es so woanders nicht gibt. Gemütlich, ohne Laptops, mit Platz zum Durchatmen.
        </p>

        <div class="flex flex-wrap items-center gap-3 text-base text-gray-500 mb-8">
          <span>
            <span class="text-gray-800 font-medium">Geöffnet:</span>
            Mo · Di · Fr · Sa · So
          </span>
          <span class="text-primary-blue">•</span>
          <span>Viet Coffee · Specialty · Vegan · To-Go</span>
        </div>

        <div class="flex flex-wrap gap-3">
          <NuxtLink to="/karte" class="btn-primary">Karte ansehen</NuxtLink>
          <NuxtLink to="/kontakt" class="btn-outline">Kontakt</NuxtLink>
        </div>
      </div>
    </div>

    <!-- Rechts: Bild -->
    <div class="hidden md:flex shrink-0 items-center justify-center">
      <img
        src="/header.png"
        alt="Café Innenraum"
        class="w-full h-140 object-contain"
      />
    </div>

  </section>
</template>
