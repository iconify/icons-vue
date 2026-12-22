<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rk7i5qwxk"/><path class="mjs_0_bsk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cards-duocolor-sharp" /></template>
<style>
.mjs_0_bsk {
  d: path("M3 8h11v13H3Z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rk7i5qwxk {
  stroke-opacity: 0.4;
  d: path("M10.214 3L21 5.157l-2.55 12.748");
}

</style>
