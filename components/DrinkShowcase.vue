<template>
  <section class="showcase">
    <div class="showcase-header">
      <h2 class="showcase-title">Unsere <em>Getränke</em></h2>
      <p class="showcase-subtitle">Drei Zutaten, drei Geschichten.</p>
    </div>

    <div
      v-for="(drink, i) in drinks"
      :key="drink.name"
      class="drink-row"
      :class="{ 'drink-row--reversed': i % 2 !== 0 }"
    >
      <div class="drink-image-col">
        <div class="drink-image-frame">
          <span class="drink-image-label">{{ drink.ingredient }}</span>
          <img :src="drink.image" :alt="drink.name" class="drink-image" />
        </div>
      </div>

      <div class="drink-content">
        <h3 class="drink-name">{{ drink.name }}</h3>

        <div class="drink-layers">
          <div v-for="layer in drink.layers" :key="layer.title" class="drink-layer">
            <span class="layer-title">{{ layer.title }}</span>
            <p class="layer-text">{{ layer.text }}</p>
          </div>
        </div>

        <div class="drink-footer">
          <span class="drink-price">{{ drink.price }}</span>
        </div>
      </div>
    </div>

    <div class="showcase-cta">
      <a href="/getraenke" class="btn-primary">Alle Getränke ansehen</a>
      <a href="/karte" class="btn-outline">Karte</a>
    </div>
  </section>
</template>

<script setup>
const drinks = [
  {
    name: 'Yuzu Matcha Tonic',
    price: '6,80 €',
    ingredient: 'Yuzu',
    image: '/yuzu-matcha.jpg',
    layers: [
      { title: 'Obere Schicht', text: 'Zeremonieller Matcha, kalt aufgeschlagen. Kräftig grün, leicht herb obenauf.' },
      { title: 'Mittlere Schicht', text: 'Yuzu-Saft. Intensiv aromatisch, zwischen Zitrone und Grapefruit.' },
      { title: 'Untere Schicht', text: 'Tonic Water. Spritzig, leicht bitter, die Grundlage.' },
    ],
  },
  {
    name: 'Coconut Cloud Matcha',
    price: '6,90 €',
    ingredient: 'Kokos',
    image: '/cloud-matcha.jpg',
    layers: [
      { title: 'Obere Schicht', text: 'Dicker weißer Schaum, spiralförmig aufgetragen, mit Matcha-Pulver bestreut. Luftig, cremig, der erste Eindruck.' },
      { title: 'Mittlere Schicht', text: 'Zeremonieller Matcha, dunkelgrün, noch in Bewegung. Kräftig, intensiv, grasig.' },
      { title: 'Untere Schicht', text: 'Kokosmilch, cremig und mild. Der sanfte Gegenpol zum Matcha.' },
    ],
  },
  {
    name: 'Strawberry Matcha Latte',
    price: '6,50 €',
    ingredient: 'Erdbeere',
    image: '/strawberry-matcha.jpg',
    layers: [
      { title: 'Obere Schicht', text: 'Drei frische Erdbeeren auf einem Spieß. Saftig, rot, der Blickfang.' },
      { title: 'Mittlere Schicht', text: 'Zeremonieller Matcha mit Milch. Kräftig grün, cremig, intensiv.' },
      { title: 'Untere Schicht', text: 'Erdbeerpüree. Süßlich, fruchtig, leuchtendes Rot.' },
    ],
  },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.showcase {
  @apply bg-white w-3/4 2xl:w-3/5 mx-auto py-16 md:py-24;
}

.showcase-header {
  @apply mb-16 md:mb-20;
}

.showcase-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-3;
  font-family: 'Playfair Display', serif;
}

.showcase-title em {
  @apply font-normal italic;
}

.showcase-subtitle {
  @apply text-gray-500 text-lg;
}

.drink-row {
  @apply flex flex-col md:flex-row items-stretch gap-12 md:gap-20 mb-20 md:mb-28;
}

.drink-row--reversed {
  @apply md:flex-row-reverse;
}

.drink-image-col {
  @apply w-full md:flex-1;
}

.drink-image-frame {
  @apply relative rounded-sm overflow-hidden border border-gray-100 bg-gray-50;
  aspect-ratio: 1 / 1;
}

.drink-image-label {
  @apply absolute top-4 left-4 text-primary-blue text-xs tracking-widest uppercase;
}

.drink-image {
  @apply absolute inset-0 w-full h-full object-cover;
}

.drink-content {
  @apply flex flex-col justify-center w-full md:flex-1;
}

.drink-name {
  @apply text-primary-blue text-3xl md:text-4xl font-light leading-tight mb-8;
  font-family: 'Playfair Display', serif;
}

.drink-layers {
  @apply flex flex-col gap-5 mb-8;
}

.drink-layer {
  @apply border-t border-gray-100 pt-4;
}

.layer-title {
  @apply text-primary-blue text-sm font-semibold tracking-wide block mb-1;
}

.layer-text {
  @apply text-gray-600 leading-relaxed;
}

.drink-footer {
  @apply flex items-center gap-6;
}

.drink-price {
  @apply text-primary-blue text-xl font-light tracking-wide;
  font-family: 'Playfair Display', serif;
}

.showcase-cta {
  @apply flex gap-4 justify-center;
}
</style>
