<template>
  <section class="showcase">
    <div class="showcase-header">
      <h2 class="showcase-title">Sommer <em>Getränke</em></h2>
    </div>

    <div
      v-for="(drink, i) in drinks"
      :key="drink.name"
      class="drink-row"
      :class="{ 'drink-row--reversed': i % 2 !== 0 }"
    >
      <div class="drink-image-col">
        <div class="drink-image-frame">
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
      <a href="/#getraenke" class="btn-primary">Alle Getränke ansehen</a>
      <a href="/#karte" class="btn-outline">Karte</a>
    </div>
  </section>
</template>

<script setup>
const drinks = [
  {
    name: 'Orange Bumble Coffee',
    price: '6,80 €',
    ingredient: 'Orange',
    image: '/bumble-coffee.png',
    layers: [
      { title: 'Obere Schicht', text: 'Cold Brew, kräftig und glatt. Dunkel, konzentriert.' },
      { title: 'Mittlere Schicht', text: 'Frischer Orangensaft. Fruchtig-säuerlich, ein heller Kontrast zum Kaffee.' },
      { title: 'Untere Schicht', text: 'Eiswürfel. Klirrend kalt, die erfrischende Basis.' },
    ],
  },
  {
    name: 'Coconut Cold Brew',
    price: '6,50 €',
    ingredient: 'Kokos',
    image: '/tonic-cafe.png',
    layers: [
      { title: 'Obere Schicht', text: 'Cold Brew, kräftig und dunkel. Intensiv, glatt.' },
      { title: 'Mittlere Schicht', text: 'Kokosmilch, cremig und mild. Der sanfte Gegenpol zum Kaffee.' },
      { title: 'Untere Schicht', text: 'Vanilleextrakt mit Kokosmilch. Süßlich, aromatisch, die weiche Basis.' },
    ],
  },
  {
    name: 'Iced Caramel Macchiato',
    price: '6,20 €',
    ingredient: 'Karamell',
    image: '/iced-macchiato.png',
    layers: [
      { title: 'Obere Schicht', text: 'Karamellsirup, goldbraun aufgeträufelt. Süß, aromatisch.' },
      { title: 'Mittlere Schicht', text: 'Espresso, frisch gezogen und kräftig. Dunkel, intensiv, langsam absinkend.' },
      { title: 'Untere Schicht', text: 'Hafermilch mit Vanille. Cremig, sanft gesüßt, die helle Basis.' },
    ],
  },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.showcase {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-12;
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
  @apply flex flex-col md:flex-row items-stretch gap-12 md:gap-20 mb-20 md:mb-15;
}

.drink-row--reversed {
  @apply md:flex-row-reverse;
}

.drink-image-col {
  @apply w-full md:flex-1;
}

.drink-image-frame {
  @apply overflow-hidden md:max-w-[85%] md:mx-auto;
}

.drink-image {
  @apply w-full h-auto block;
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
  @apply text-gray-600 text-lg leading-relaxed;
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
