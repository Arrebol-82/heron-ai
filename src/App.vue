<script setup lang="ts">
import Frame from "./components/Frame.vue";
import TheHeader from "./components/TheHeader.vue";
import Audience from "./sections/Audience.vue";
import Hero from "./sections/Hero.vue";
import Intro from "./sections/Intro.vue";
import Problems from "./sections/Problems.vue";
import TheFooter from "./components/TheFooter.vue";
import Cta from "./components/Cta.vue";
</script>

<template>
  <TheHeader />
  <Frame />

  <div class="viewport-mask mask-top" aria-hidden="true"></div>
  <div class="viewport-mask mask-bottom" aria-hidden="true"></div>

  <main>
    <Hero />
    <Intro />
    <Problems />
    <Audience />
    <Cta />
  </main>

  <footer>
    <TheFooter />
  </footer>
</template>

<style scoped>
.viewport-mask {
  position: fixed;
  left: 0;
  right: 0;
  height: 0.8rem;
  z-index: 90;
  pointer-events: none;
  background-image: url("./assets/bg.svg");
  background-repeat: repeat;
  background-position: top left;
}

.mask-top {
  top: 0;
}

.mask-bottom {
  bottom: 0;
}
</style>
