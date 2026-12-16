<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="lo6wllhpp"/><path class="k9m6q_bly"/><path class="vf-ay4rvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:keycloak" /></template>
<style>
.k9m6q_bly {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M30.548 16.203h11.955v15.485H30.485M20.003 13.5l-6 10.5l6 10.5");
}

.lo6wllhpp {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m37.07 31.688l-4.565 7.905H14.5L5.497 24L14.5 8.407h18.005l4.501 7.796");
}

.vf-ay4rvj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m26.503 13.5l6 10.5l-6 10.5M10 16.203h5.958m5 0h4.59M9.936 31.688h5.959m5 0h4.59");
}

</style>
