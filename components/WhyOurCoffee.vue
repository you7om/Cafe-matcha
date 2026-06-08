<template>
  <section class="why">

    <h2 class="why-title">Mehr als nur <em>Kaffee.</em></h2>

    <div class="why-inner">
      <div class="why-image-col">
        <picture>
          <source media="(max-width: 767px)" srcset="/coffee-cup-mobile.png" />
          <img src="/coffee-cup.png" alt="Kaffee von oben" class="why-image" />
        </picture>
      </div>

      <ul class="why-list">
        <li
          v-for="reason in reasons"
          :key="reason.text"
          class="why-item"
        >
          <span class="why-dot" />
          <span class="why-text-full">{{ reason.text }}</span>
          <span class="why-text-short">{{ reason.short }}</span>
        </li>
      </ul>
    </div>

  </section>
</template>

<script setup>
const reasons = [
  { text: 'Unser Kaffee wird aus sorgfältig ausgewählten Bohnen hergestellt und überzeugt durch seinen aromatischen Geschmack.', short: 'Unser Kaffee schmeckt besonders aromatisch und ausgewogen.' },
  { text: 'Die Bohnen werden schonend geröstet, damit sich ihr volles Aroma entfalten kann.', short: 'Die Bohnen werden schonend geröstet.' },
  { text: 'Unser Kaffee bietet die perfekte Balance zwischen Geschmack, Stärke und Bekömmlichkeit.', short: 'Unser Kaffee hat eine hohe Qualität.' },
  { text: 'Durch die hohe Qualität der Zutaten genießen Sie bei jeder Tasse ein besonderes Kaffeeerlebnis.', short: 'Jede Tasse sorgt für echten Genuss.' },
  { text: 'Unser Kaffee eignet sich sowohl für einen energiereichen Start in den Tag als auch für entspannte Momente zwischendurch.', short: 'Er passt perfekt zu jeder Tageszeit.' },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.why {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-14;
}

.why-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight 
  mb-12 md:mb-16;
  font-family: 'Playfair Display', serif;
}

.why-title em {
  @apply font-normal italic;
}

.why-inner {
  @apply flex flex-row items-center justify-between md:gap-20;
}

@media (max-width: 767px) {
  .why-inner::after {
    content: '';
    display: table;
    clear: both;
  }
}

.why-image-col {
  @apply -ml-6 md:ml-0 float-left md:float-none w-2/5 md:w-auto md:flex-1 mr-3 md:mr-0;
}

@media (min-width: 768px) {
  .why-image-col {
    shape-outside: circle(50%);
  }
}

.why-image {
  @apply w-full object-cover md:aspect-square md:rounded-full;
}

.why-list {
  @apply flex flex-col gap-11 md:gap-8 list-none md:flex-1;
}

.why-item {
  @apply flex items-start gap-3;
}

.why-item:nth-child(1),
.why-item:nth-child(5) {
  margin-left: -6px;
}
.why-item:nth-child(2),
.why-item:nth-child(4) {
  margin-left: 10px;
}
.why-item:nth-child(3) {
  margin-left: 19px;
}

@media (min-width: 768px) {
  .why-item:nth-child(1),
  .why-item:nth-child(5) {
    margin-left: 0;
  }
  .why-item:nth-child(2),
  .why-item:nth-child(4) {
    margin-left: 28px;
  }
  .why-item:nth-child(3) {
    margin-left: 40px;
  }
}

.why-dot {
  @apply shrink-0 w-2 h-2 rounded-full bg-primary-blue mt-2;
}

.why-text-full {
  @apply hidden md:inline text-gray-800 text-lg leading-relaxed;
}

.why-text-short {
  @apply inline md:hidden text-gray-800 text-lg leading-relaxed;
}
</style>
