<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pkld_fqru"/><path class="x8wj1nzvd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-edit-corner-duocolor" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.pkld_fqru {
  stroke-opacity: 0.4;
  d: path("M14 21v-3l3.293-3.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L17 21z");
}

.x8wj1nzvd {
  d: path("M10 21H6a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h10.02M8 9V7a4 4 0 0 1 8 0v2");
}

</style>
