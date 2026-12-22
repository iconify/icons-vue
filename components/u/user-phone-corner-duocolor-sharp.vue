<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="x0vahgbxq"/><path class="cj6qpiaxe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-phone-corner-duocolor-sharp" /></template>
<style>
.cj6qpiaxe {
  d: path("M5 7a4 4 0 1 0 8 0a4 4 0 0 0-8 0M3 21a6 6 0 0 1 7.767-5.736");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.x0vahgbxq {
  stroke-opacity: 0.4;
  d: path("m17 16l-1-1h-1v1a5 5 0 0 0 5 5h1v-1l-1-1");
}

</style>
