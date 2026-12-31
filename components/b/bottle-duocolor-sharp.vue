<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="enih7cc0m"/><path class="wl47c4lve"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bottle-duocolor-sharp" /></template>
<style>
.enih7cc0m {
  stroke-opacity: 0.4;
  d: path("M7 14h10");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wl47c4lve {
  d: path("M10 7V3h4v4c0 2 3 3 3 6v8H7v-8c0-3 3-4 3-6m0 0h4");
}

</style>
