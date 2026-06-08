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
          <a href="/#besuch" class="btn-outline">Öffnungszeiten</a>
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
  @apply bg-white flex flex-col md:flex-row justify-between md:gap-12
  items-stretch w-full md:w-3/4 2xl:w-3/5 mx-auto py-12;
  position: relative;
  overflow: hidden;
}

/* Mobil: Gradient von transparent oben → weiß unten */
.header::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(255, 255, 255, 1) 0%,
    rgba(255, 255, 255, 0.97) 28%,
    rgba(255, 255, 255, 0.35) 58%,
    rgba(255, 255, 255, 0) 100%
  );
  z-index: 1;
}

@media (max-width: 767px) {
  .header {
    min-height: 88vh;
    justify-content: flex-end;
  }
}

@media (min-width: 768px) {
  .header {
    overflow: visible;
  }
  .header::before {
    display: none;
  }
}

.content {
  @apply flex flex-col px-6  md:px-0 ;
  position: relative;
  z-index: 2;
}

@media (min-width: 768px) {
  .content {
    position: static;
    z-index: auto;
  }
}

.content-inner {
  @apply flex flex-col justify-center gap-2 w-full max-w-lg h-full;
}

.eyebrow {
  @apply text-primary-blue text-xs font-semibold tracking-widest uppercase mb-4 md:mb-6;
}

.headline {
  @apply text-primary-blue text-5xl md:text-6xl lg:text-7xl font-light leading-tight mb-4 md:mb-6;
  font-family: 'Playfair Display', serif;
}

.headline em {
  @apply font-normal italic;
}

.description {
  @apply hidden md:block text-gray-800 text-lg leading-relaxed mb-6 md:mb-8;
}

.hours-row {
  @apply flex flex-wrap items-center gap-3 text-base text-gray-800 mb-8;
}

.hours-label {
  @apply text-gray-800 font-semibold;
}

.buttons {
  @apply flex flex-wrap gap-3;
}

.image-col {
  /* Mobil: Hintergrundbild */
  position: absolute;
  inset: 0;
  z-index: 0;
  width: 100%;
  height: 100%;
}

@media (min-width: 768px) {
  .image-col {
    position: static;
    display: flex;
    flex-shrink: 0;
    order: 1;
    width: 20rem;
    height: auto;
    aspect-ratio: 4 / 5;
  }
}

@media (min-width: 1024px) {
  .image-col { width: 24rem; }
}

@media (min-width: 1280px) {
  .image-col { width: 27.5rem; }
}

.hero-image {
  @apply w-full h-full object-cover;
  object-position: center 25%;
}

@media (min-width: 768px) {
  .hero-image {
    object-position: center center;
  }
}
</style>
