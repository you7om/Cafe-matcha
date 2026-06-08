<template>
  <section class="showcase">
    <div class="showcase-header">
      <h2 class="showcase-title">Sommer <em>Getränke</em></h2>
    </div>

    <div class="drink-grid">
      <div v-for="drink in drinks" :key="drink.name" class="drink-card">
        <div class="drink-image-frame">
          <img :src="drink.image" :alt="drink.name" class="drink-image" />
        </div>

        <h3 class="drink-name">{{ drink.name }}</h3>
        <p class="drink-desc">{{ drink.desc }}</p>
        <span class="drink-price">{{ drink.price }}</span>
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
    image: '/bumble-coffee.png',
    desc: 'Cold Brew trifft auf frischen Orangensaft – fruchtig, kühl und erfrischend anders.',
  },
  {
    name: 'Coconut Cold Brew',
    price: '6,50 €',
    image: '/tonic-cafe.png',
    desc: 'Kräftiger Cold Brew mit cremiger Kokosmilch und einem Hauch Vanille.',
  },
  {
    name: 'Iced Caramel Macchiato',
    price: '6,20 €',
    image: '/iced-macchiato.png',
    desc: 'Espresso, Hafermilch und Karamell – süß, kräftig und perfekt gekühlt.',
  },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.showcase {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-14;
}

.showcase-header {
  @apply mb-16 md:mb-20;
}

.showcase-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight;
  font-family: 'Playfair Display', serif;
}

.showcase-title em {
  @apply font-normal italic;
}

.showcase-subtitle {
  @apply text-gray-500 text-lg;
}

.drink-grid {
  @apply grid grid-cols-1 md:grid-cols-3 gap-12 md:gap-10 mb-4;
}

.drink-card {
  @apply flex flex-col items-center text-center;
}

.drink-image-frame {
  @apply overflow-hidden w-full max-w-[85%] h-80 md:h-96 flex items-center justify-center mb-6;
}

.drink-image {
  @apply max-w-full max-h-full w-auto h-auto object-contain block;
}

.drink-name {
  @apply text-primary-blue text-2xl md:text-3xl font-light leading-tight mb-2;
  font-family: 'Playfair Display', serif;
}

.drink-price {
  @apply text-primary-blue text-lg font-light tracking-wide mb-3;
  font-family: 'Playfair Display', serif;
}

.drink-desc {
  @apply text-gray-600 text-base leading-relaxed max-w-xs;
}

.showcase-cta {
  @apply flex gap-4 justify-center mt-13;
}
</style>
