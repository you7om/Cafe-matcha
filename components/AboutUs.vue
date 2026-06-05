<template>
  <section class="about">
    <div class="image-col">
      <img src="/espresso-about.jpg" alt="Espresso" class="about-image" />
    </div>

    <div class="content">
      <h2 class="headline">
        Kein Kompromiss bei der Qualität
      </h2>

      <p class="body">
        Moku ist ein kleines Café mit großer Leidenschaft für guten Kaffee. Wir
        beziehen unsere Bohnen direkt von kleinen Röstereien, arbeiten
        ausschließlich mit Specialty-Coffee-Qualität und machen keine Kompromisse
        bei der Zubereitung. Jede Tasse wird frisch auf Bestellung gemacht.
        Das dauert etwas länger, macht aber den Unterschied.
      </p>

      <p class="body !mb-0">
        Unsere Getränke kombinieren hochwertigen Kaffee mit ungewöhnlichen
        Zutaten: Kokosmilch, frischen Früchten, aromatischen Sirupen. Jedes Getränk ist
        anders, jede Saison bringt etwas Neues.
      </p>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
@reference "../assets/css/main.css";

.about {
  @apply bg-white flex flex-col md:flex-row justify-between gap-12
  items-stretch w-full md:w-3/4 2xl:w-3/5 md:mx-auto py-16 md:py-24;
}

.image-col {
  @apply order-2 md:order-1 shrink-0 w-full md:w-96 relative min-h-72;
}

.about-image {
  @apply absolute inset-0 w-full h-full object-cover;
}

.content {
  @apply order-1 md:order-2 flex flex-col justify-center max-w-lg px-6 md:px-0;
}

.eyebrow {
  @apply text-primary-blue text-xs tracking-widest uppercase mb-4 md:mb-6;
}

.headline {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-6 md:mb-8;
  font-family: 'Playfair Display', serif;
}

.headline em {
  @apply font-normal italic;
}

.body {
  @apply text-gray-700 text-lg leading-relaxed mb-4 text-justify;
}
</style>
