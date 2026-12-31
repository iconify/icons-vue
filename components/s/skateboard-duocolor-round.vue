<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="bp47o-ogp"/><path class="tdqw6pbet"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skateboard-duocolor-round" /></template>
<style>
.bp47o-ogp {
  stroke-opacity: 0.4;
  d: path("M6 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tdqw6pbet {
  d: path("m3 9l1.992 1.328a4 4 0 0 0 2.22.672h9.577a4 4 0 0 0 2.219-.672L21 9");
}

</style>
