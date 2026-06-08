<template>
  <section class="menu">
    <div class="menu-doodles" aria-hidden="true">
      <span class="doodle doodle-croissant" />
    </div>

    <h2 class="menu-title">Unsere <em>Karte</em></h2>

    <div class="menu-grid">
      <div class="menu-col">
        <span class="col-label">Kaffee</span>
        <ul class="item-list">
          <li v-for="item in kaffee" :key="item.name" class="menu-item">
            <div class="item-header">
              <span class="item-name">{{ item.name }}</span>
              <span class="item-price">{{ item.price }}</span>
            </div>
            <p v-if="item.desc" class="item-desc">{{ item.desc }}</p>
          </li>
        </ul>

        <div class="extras">
          <span class="col-label">Extras</span>
          <ul class="extras-list">
            <li v-for="extra in extras" :key="extra.name" class="extra-item">
              <span class="extra-name">{{ extra.name }}</span>
              <span class="extra-price">{{ extra.price }}</span>
            </li>
          </ul>
          <p class="extras-note">Hafermilch, Kokosmilch und laktosefreie Milch ohne Aufpreis</p>
        </div>
      </div>

      <div class="menu-col">
        <div>
          <span class="col-label">Brunch</span>
          <ul class="item-list">
            <li v-for="item in brunch" :key="item.name" class="menu-item">
              <div class="item-header">
                <span class="item-name">
                  {{ item.name }}
                  <span v-if="item.vegan" class="vegan-badge" title="Vegan">V</span>
                </span>
                <span class="item-price">{{ item.price }}</span>
              </div>
              <p v-if="item.desc" class="item-desc">{{ item.desc }}</p>
              <div v-if="item.extras" class="item-extras">
                <p v-for="extra in item.extras" :key="extra.name" class="item-extra-line">
                  + {{ extra.name }} <span class="item-extra-price">{{ extra.price }}</span>
                </p>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const brunch = [
  { name: 'Frühstücks-Bagel mit Frischkäse und Lachs', price: '8,90 €', desc: 'Frisch gebackener Bagel mit cremigem Frischkäse, geräuchertem Lachs, roten Zwiebeln und Kapern.' },
  {
    name: 'Avocado-Toast mit Tomaten und Kresse',
    price: '7,50 €',
    vegan: true,
    desc: 'Geröstetes Sauerteigbrot, belegt mit cremiger Avocado, Cherrytomaten, Kresse und einer feinen Zitronennote.',
    extras: [
      { name: 'Räucherlachs', price: '+3 €' },
      { name: 'Spiegelei', price: '+1,5 €' },
    ],
  },
  { name: 'Joghurt-Bowl mit Beeren und Granola', price: '6,80 €', desc: 'Frischer Joghurt, verfeinert mit Beeren, knusprigem Granola und einem Hauch Honig.' },
  { name: 'Belgische Waffeln mit Ahornsirup und Obst', price: '8,20 €', vegan: true, desc: 'Fluffige Waffeln, serviert mit Ahornsirup und frischem Obst.' },
  {
    name: 'Rührei mit Kräutern und Vollkornbrot',
    price: '7,20 €',
    desc: 'Cremiges Rührei mit frischen Kräutern, serviert auf geröstetem Vollkornbrot.',
    extras: [
      { name: 'Speck', price: '+2 €' },
      { name: 'Avocado', price: '+2 €' },
    ],
  },
]

const kaffee = [
  { name: 'Espresso', price: '2,80 €' },
  { name: 'Americano', price: '3,20 €' },
  { name: 'Latte', price: '4,20 €' },
  { name: 'Cappuccino', price: '3,90 €' },
  { name: 'Flat White', price: '4,50 €' },
  { name: 'Matcha Latte', price: '4,60 €' },
]

const extras = [
  { name: '+ To go' },
  { name: '+ Hafermilch' },
  { name: '+ Kokosmilch' },
  { name: '+ Laktosefreie Milch' },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.menu {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-14 relative overflow-hidden;
}

.menu-doodles {
  @apply absolute inset-0 pointer-events-none z-0;
}

.doodle {
  @apply absolute block bg-primary-blue/25;
  mask-repeat: no-repeat;
  mask-size: contain;
  mask-position: center;
  -webkit-mask-repeat: no-repeat;
  -webkit-mask-size: contain;
  -webkit-mask-position: center;
}

.doodle-croissant {
  @apply bottom-16 right-1 w-20 h-20 md:w-28 md:h-28 bg-primary-blue/80;
  mask-image: url('/croissant-svgrepo-com.svg');
  -webkit-mask-image: url('/croissant-svgrepo-com.svg');
}

.menu-title {
  @apply relative z-10 text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-12 md:mb-16;
  font-family: 'Playfair Display', serif;
}

.menu-title em {
  @apply font-normal italic;
}

.menu-grid {
  @apply relative z-10 grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-20 mb-16;
}

.menu-col {
  @apply flex flex-col justify-between;
}

.col-label {
  @apply text-primary-blue text-xl md:text-2xl font-bold tracking-wide uppercase block mb-5;
}

.item-list {
  @apply list-none flex flex-col;
}

.menu-item {
  @apply border-t border-gray-100 py-4;
}

.item-header {
  @apply flex justify-between items-baseline gap-4;
}

.item-name {
  @apply text-primary-blue font-medium;
}

.vegan-badge {
  @apply inline-flex items-center justify-center w-4 h-4 ml-1.5 text-[10px] leading-none
  text-green-600 border border-green-600 rounded-full align-middle;
}

.item-price {
  @apply text-primary-blue text-base font-medium shrink-0;
}

.item-desc {
  @apply text-gray-600 text-base mt-1 leading-relaxed;
}

.item-extras {
  @apply mt-2 flex flex-col gap-0.5;
}

.item-extra-line {
  @apply text-gray-600 text-base leading-relaxed;
}

.item-extra-price {
  @apply text-primary-blue/70 text-sm font-semibold ml-1;
}

.item-note {
  @apply text-gray-400 text-sm mt-3;
}

.extras {
  @apply border-t border-gray-200 mt-10 pt-10;
}

.extras-list {
  @apply list-none grid grid-cols-2 gap-x-8 mt-5;
}

.extra-item {
  @apply flex justify-between border-t border-gray-100 py-3 text-base;
}

.extra-name {
  @apply text-primary-blue;
}

.extra-price {
  @apply text-gray-500;
}

.extras-note {
  @apply text-gray-400 text-sm mt-6 pb-4;
}
</style>
