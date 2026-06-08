<template>
  <section class="visit">
    <h2 class="visit-title">Besuch uns im <em>Moku</em></h2>

    <div class="visit-grid">
      <div class="visit-block">
        <span class="block-label">Öffnungszeiten</span>
        <ul class="hours-list">
          <li v-for="row in hours" :key="row.day" class="hours-row">
            <span class="hours-day">{{ row.day }}</span>
            <span class="hours-time" :class="{ 'hours-closed': row.closed }">
              {{ row.closed ? 'Geschlossen' : row.time }}
            </span>
          </li>
        </ul>
      </div>

      <div class="visit-block md:pl-12">
        <span class="block-label">Adresse & Kontakt</span>
        <ul class="info-list">
          <li class="info-row">
            <svg class="info-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1 1 15 0Z" />
            </svg>
            <div class="info-text">
              <span>Mondgasse 7</span>
              <span class="info-sub">01067 Dresden</span>
            </div>
          </li>
          <li class="info-row">
            <svg class="info-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21.75 6.75v10.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0 0 19.5 4.5h-15a2.25 2.25 0 0 0-2.25 2.25m19.5 0v.243a2.25 2.25 0 0 1-1.07 1.916l-7.5 4.615a2.25 2.25 0 0 1-2.36 0L3.32 8.91a2.25 2.25 0 0 1-1.07-1.916V6.75" />
            </svg>
            <span class="info-text">hallo@moku-cafe.de</span>
          </li>
          <li class="info-row">
            <svg class="info-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 6.75Z" />
            </svg>
            <span class="info-text">+49 351 12345678</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
const hours = [
  { day: 'Montag', closed: true },
  { day: 'Dienstag', time: '09:00 – 17:00 Uhr' },
  { day: 'Mittwoch', time: '10:00 – 17:00 Uhr' },
  { day: 'Donnerstag', time: '09:00 – 17:00 Uhr' },
  { day: 'Freitag', time: '09:00 – 18:00 Uhr' },
  { day: 'Samstag', time: '09:00 – 18:00 Uhr' },
  { day: 'Sonntag', time: '10:00 – 16:00 Uhr' },
]
</script>

<style scoped>
@reference "../assets/css/main.css";

.visit {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-14;
}

.visit-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-12 md:mb-16;
  font-family: 'Playfair Display', serif;
}

.visit-title em {
  @apply font-normal italic;
}

.visit-grid {
  @apply grid grid-cols-1 md:grid-cols-2 gap-12 md:gap-20;
}

.visit-block {
  @apply flex flex-col;
}

.block-label {
  @apply text-primary-blue text-xs font-semibold tracking-widest uppercase block mb-5;
}

.hours-list {
  @apply list-none flex flex-col gap-0;
}

.hours-row {
  @apply flex justify-between border-t border-gray-100 py-3 text-gray-800;
}

.hours-day {
  @apply font-medium text-primary-blue;
}

.hours-time {
  @apply text-gray-600;
}

.hours-closed {
  @apply text-gray-600;
}

.info-list {
  @apply list-none flex flex-col;
}

.info-row {
  @apply flex items-start gap-4 border-t border-gray-100 py-4 text-gray-800;
}

.info-icon {
  @apply shrink-0 w-5 h-5 text-primary-blue mt-0.5;
}

.info-text {
  @apply flex flex-col gap-0.5;
}

.info-sub {
  @apply text-gray-600 text-sm;
}
</style>
