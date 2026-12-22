<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zunbd81nu"/><path class="afrt3obwd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-5-duotone" /></template>
<style>
.afrt3obwd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21h18M5 21V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16M9 8h1m4 0h1m-6 4h1m4 0h1m-6 4h1m4 0h1");
}

.ft5dv1b6b {
  fill: none;
}

.zunbd81nu {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 21V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16Z");
}

</style>
