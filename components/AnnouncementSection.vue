<template>
  <section class="announcements">
    <h2 class="announcements-title">
      Aktuelles im <em>Moku</em> Café
    </h2>

    <div class="announcements-grid">
      <div class="card">
        <h3 class="card-title">Coffee-Tasting samstags</h3>
        <p class="card-body">
          Jeden Samstag bieten wir ein kleines Coffee-Tasting an. Drei Sorten
          zum Vergleichen, mit kurzer Erklärung zu Herkunft und Röstung.
          Keine Anmeldung nötig, solange Plätze frei sind.
        </p>
      </div>

      <div class="card">
        <h3 class="card-title">Neu: Mittwochs geöffnet</h3>
        <p class="card-body">
          Ab dem 1. Juli haben wir auch mittwochs geöffnet, von 10 bis 17 Uhr.
        </p>
      </div>

      <div class="card">
        <h3 class="card-title">Saisonale Karte</h3>
        <p class="card-body">
          Unsere Sommerkarte ist da. Neue Getränke, neue Kombinationen, dazu
          frische Säfte und kalte Spezialitäten für warme Tage. Schaut vorbei
          und probiert euch durch, solange der Vorrat reicht.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
@reference "../assets/css/main.css";

.announcements {
  @apply bg-white w-full px-6 md:px-0 md:w-3/4 2xl:w-3/5 md:mx-auto py-8 md:py-14;
}

.announcements-title {
  @apply text-primary-blue text-4xl md:text-5xl font-light leading-tight mb-12;
  font-family: 'Playfair Display', serif;
}

.announcements-title em {
  @apply font-normal italic;
}

.announcements-grid {
  @apply grid grid-cols-1 md:grid-cols-3 gap-10 md:gap-12;
}

.card {
  @apply border-1 border-primary-blue rounded-md bg-white px-6 py-8;
  box-shadow: -10px 10px 0 0 var(--color-primary-blue);
}

.card-title {
  @apply text-primary-blue text-2xl font-bold uppercase tracking-wide mb-3 leading-tight;
}

.card-body {
  @apply text-gray-800 text-base leading-relaxed mb-2;
}
</style>
