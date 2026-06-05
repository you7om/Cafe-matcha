<template>
  <section class="header">
    <div class="content">
      <div class="content-inner">
        <p class="eyebrow">
          Coffee · Spezialitäten · Vegan — Mondgasse 7, Dresden
        </p>

        <h1 class="headline">
          <em>Moku</em> Café
        </h1>

        <p class="description">
          Wir sind ein kleines Café in Dresden mit einer großen Leidenschaft für
          guten Kaffee. Specialty Coffee aus fairem Anbau, kreative Getränke mit
          frischen Früchten oder Kokosmilch und jede Saison etwas Neues.
          Handgefertigt, immer auf Bestellung.
        </p>

        <div class="hours-row">
          <span>
            <span class="hours-label">Geöffnet:</span>
            Di · Mi · Fr · Sa · So
          </span>
        </div>

        <div class="buttons">
          <a href="/#karte" class="btn-primary">Karte ansehen</a>
          <a href="/#besuch" class="btn-outline">Kontakt</a>
        </div>
      </div>
    </div>

    <div class="image-col">
      <img src="/header.jpg" alt="Café Innenraum" class="hero-image" />
    </div>
  </section>
</template>

<style scoped>
@reference "../assets/css/main.css";

.header {
  @apply bg-white flex flex-col md:flex-row justify-between md:gap-12 items-stretch w-full md:w-3/4 2xl:w-3/5 mx-auto md:pt-10;
}

.content {
  @apply flex flex-col px-6 py-8 md:px-0 md:py-20;
}

.content-inner {
  @apply flex flex-col justify-around w-full max-w-lg h-full;
}

.eyebrow {
  @apply text-primary-blue text-xs tracking-widest uppercase mb-4 md:mb-6;
}

.headline {
  @apply text-primary-blue text-5xl md:text-6xl lg:text-7xl font-light leading-tight mb-4 md:mb-6;
  font-family: 'Playfair Display', serif;
}

.headline em {
  @apply font-normal italic;
}

.description {
  @apply text-gray-700 text-lg leading-relaxed mb-6 md:mb-8;
}

.hours-row {
  @apply flex flex-wrap items-center gap-3 text-base text-gray-500 mb-8;
}

.hours-label {
  @apply text-gray-800 font-medium;
}

.buttons {
  @apply flex flex-wrap gap-3;
}

.image-col {
  @apply flex order-first md:order-last shrink-0 w-full h-64 sm:h-80 md:w-80 md:h-auto lg:w-96 xl:w-110;
}

.hero-image {
  @apply w-full h-full object-cover;
}
</style>
