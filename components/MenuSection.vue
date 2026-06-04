<template>
  <section class="menu">
    <h2 class="menu-title">Die <em>Karte</em></h2>

    <div class="menu-grid">
      <div class="menu-col">
        <span class="col-label">Matcha</span>
        <ul class="item-list">
          <li v-for="item in matcha" :key="item.name" class="menu-item">
            <div class="item-header">
              <span class="item-name">{{ item.name }}</span>
              <span class="item-price">{{ item.price }}</span>
            </div>
            <p v-if="item.desc" class="item-desc">{{ item.desc }}</p>
          </li>
        </ul>
      </div>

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
      </div>
    </div>

    <div class="extras">
      <span class="col-label">Extras</span>
      <ul class="extras-list">
        <li v-for="extra in extras" :key="extra.name" class="extra-item">
          <span class="extra-name">{{ extra.name }}</span>
          <span class="extra-price">{{ extra.price }}</span>
        </li>
      </ul>
      <p class="extras-note">Artikel mit „iced" ohne Aufpreis erhältlich.</p>
    </div>
  </section>
</template>

<script setup>
const matcha = [
  { name: 'Classic Matcha Latte', price: '4,80 €', desc: 'Zeremonieller Matcha, Hafermilch.' },
  { name: 'Yuzu Matcha Tonic', price: '6,80 €', desc: 'Matcha, Yuzu-Saft, Tonic Water. Nur kalt.' },
  { name: 'Strawberry Matcha Latte', price: '6,50 €', desc: 'Matcha, Erdbeerpüree, Milch. Nur kalt.' },
  { name: 'Coconut Cloud Matcha', price: '6,90 €', desc: 'Matcha, Kokosmilch, cremiger Schaum. Nur kalt.' },
  { name: 'Hojicha Sesam Latte', price: '6,20 €', desc: 'Gerösteter Hojicha, schwarzer Sesam, Hafermilch.' },
  { name: 'Sakura Matcha Latte', price: '6,50 €', desc: 'Matcha, Kirschblütensirup, Reismilch. Nur im Frühling.' },
]

const kaffee = [
  { name: 'Espresso', price: '2,80 €' },
  { name: 'Americano', price: '3,20 €' },
  { name: 'Latte', price: '4,20 €' },
  { name: 'Cappuccino', price: '3,90 €' },
  { name: 'Flat White', price: '4,50 €' },
  { name: 'Dirty Matcha', price: '5,50 €', desc: 'Espresso über Matcha. Kräftig, intensiv, nur kalt.' },
]

const extras = [
  { name: '+ Iced', price: '0,30 €' },
  { name: '+ To go', price: '0,20 €' },
  { name: '+ Hafermilch', price: '0,20 €' },
  { name: '+ Kokosmilch', price: '0,50 €' },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.menu {
  @apply bg-white w-3/4 2xl:w-3/5 mx-auto py-16 md:py-24;
}

.menu-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-12 md:mb-16;
  font-family: 'Playfair Display', serif;
}

.menu-title em {
  @apply font-normal italic;
}

.menu-grid {
  @apply grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-20 mb-16;
}

.menu-col {
  @apply flex flex-col;
}

.col-label {
  @apply text-primary-blue text-xs tracking-widest uppercase block mb-5;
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

.item-price {
  @apply text-gray-500 text-sm shrink-0;
}

.item-desc {
  @apply text-gray-500 text-sm mt-1 leading-snug;
}

.extras {
  @apply border-t border-gray-200 pt-10;
}

.extras-list {
  @apply list-none grid grid-cols-2 md:grid-cols-4 gap-x-8 mt-5;
}

.extra-item {
  @apply flex justify-between border-t border-gray-100 py-3 text-sm;
}

.extra-name {
  @apply text-primary-blue;
}

.extra-price {
  @apply text-gray-500;
}

.extras-note {
  @apply text-gray-400 text-sm mt-6;
}
</style>
