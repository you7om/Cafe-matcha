<template>
  <section class="why">

    <h2 class="why-title">Mehr als nur ein <em>Getränk.</em></h2>

    <div class="why-inner">
      <div class="why-image-col">
        <img src="/matcha-top.jpg" alt="Matcha von oben" class="why-image" />
      </div>

      <ul class="why-list">
        <li
          v-for="reason in reasons"
          :key="reason.text"
          class="why-item"
          :style="{ marginLeft: reason.offset + 'px' }"
        >
          <span class="why-dot" />
          <span class="why-text">{{ reason.text }}</span>
        </li>
      </ul>
    </div>

  </section>
</template>

<script setup>
const reasons = [
  { text: 'Fokus ohne Nervosität – L-Theanin und Koffein wirken zusammen, nicht gegeneinander.', offset: 0 },
  { text: 'Mehr Energie, kein Absturz – kein Kreislauf aus Hoch und Tief.', offset: 28 },
  { text: 'Voller Antioxidantien – EGCG, einer der stärksten Pflanzenstoffe überhaupt.', offset: 40 },
  { text: 'Intensiv grün durch Chlorophyll – nicht gefärbt, einfach echt.', offset: 28 },
  { text: 'Ein Moment nur für dich – Zubereitung als bewusstes Ritual.', offset: 0 },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.why {
  @apply bg-white w-3/4 2xl:w-3/5 mx-auto py-16 md:py-24;
}

.why-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-12 md:mb-16;
  font-family: 'Playfair Display', serif;
}

.why-title em {
  @apply font-normal italic;
}

.why-inner {
  @apply flex flex-col md:flex-row items-center gap-12 md:gap-20;
}

.why-image-col {
  @apply shrink-0 w-full md:flex-1;
}

.why-image {
  @apply w-full aspect-square object-cover rounded-full;
}

.why-list {
  @apply flex flex-col gap-8 list-none md:flex-1;
}

.why-item {
  @apply flex items-start gap-4;
}

.why-dot {
  @apply shrink-0 w-2 h-2 rounded-full bg-primary-blue mt-2;
}

.why-text {
  @apply text-gray-700 text-lg leading-snug;
}
</style>
