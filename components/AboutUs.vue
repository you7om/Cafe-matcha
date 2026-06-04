<template>
  <section class="about">
    <div class="image-col">
      <img src="/matcha-whisk.jpg" alt="Matcha Chasen" class="about-image" />
    </div>

    <div class="content">
      <h2 class="headline">
        Kein Kompromiss bei der <em>Zubereitung</em>
      </h2>

      <p class="body">
        Moku ist ein kleines Café mit großer Leidenschaft für Matcha. Wir beziehen
        unseren Matcha direkt von kleinen Teegärten in Uji und Nishio, arbeiten
        ausschließlich mit zeremonieller Qualität und machen keine Kompromisse bei
        der Zubereitung. Jeder Matcha wird frisch mit dem Chasen aufgeschlagen.
        Das dauert etwas länger, macht aber den Unterschied.
      </p>

      <p class="body">
        Unsere Getränke kombinieren diesen Matcha mit ungewöhnlichen Zutaten:
        Kokos, Yuzu, Sesam, Ube. Jedes Getränk ist anders, jede Saison bringt
        etwas Neues.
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
  items-stretch w-3/4 2xl:w-3/5 mx-auto py-16 md:py-24;
}

.image-col {
  @apply shrink-0 w-full md:w-96 relative min-h-64;
}

.about-image {
  @apply absolute inset-0 w-full h-full object-cover rounded-sm;
}

.content {
  @apply flex flex-col justify-center max-w-lg;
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
  @apply text-gray-700 text-lg leading-relaxed mb-4;
}
</style>
