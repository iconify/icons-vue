<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zczc9ccrp"/><path class="nr21gyvoc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-duocolor" /></template>
<style>
.nr21gyvoc {
  d: path("M4 8v10a2 2 0 0 0 2 2h4.127M20 11V8M4 8l1-2c.613-1.226 1.387-2 2-2h10c.613 0 1.387.774 2 2l1 2M4 8h16");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zczc9ccrp {
  stroke-opacity: 0.4;
  d: path("M21 15v1a2 2 0 0 1-2 2h-5m3-3l-3 3l3 3");
}

</style>
