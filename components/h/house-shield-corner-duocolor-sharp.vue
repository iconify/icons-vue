<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="w8qd7s_ai"/><path class="lxyclxbeq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-shield-corner-duocolor-sharp" /></template>
<style>
.lxyclxbeq {
  d: path("M11.567 21H4V10l8-7l7.57 6.623");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.w8qd7s_ai {
  stroke-opacity: 0.4;
  d: path("M18 15h3v2c0 2-1.25 3.25-3 4c-1.75-.75-3-2-3-4v-2z");
}

</style>
