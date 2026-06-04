<template>
  <div>
    <TheHeader />
    <div id="uber-uns"><AboutUs /></div>
    <div id="aktuelles"><AnnouncementSection /></div>
    <div id="getraenke"><DrinkShowcase /></div>
    <div id="matcha"><WhyMatcha /></div>

    <div id="karte"><MenuSection /></div>
    <div id="besuch"><VisitSection /></div>
  </div>
</template>

<script setup>
import TheHeader from "~/components/TheHeader.vue";
import AnnouncementSection from "~/components/AnnouncementSection.vue";
import AboutUs from "~/components/AboutUs.vue";
import DrinkShowcase from "~/components/DrinkShowcase.vue";
import WhyMatcha from "~/components/WhyMatcha.vue";
import MenuSection from "~/components/MenuSection.vue";
import VisitSection from "~/components/VisitSection.vue";
</script>

<style scoped></style>
