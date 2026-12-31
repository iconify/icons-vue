<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bywockbiu"/><path class="m0ira5ziq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:houses-duotone-round" /></template>
<style>
.bywockbiu {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 21H3v-5.81a4 4 0 0 1 1.366-3.01l1.134-.992a3.795 3.795 0 0 1 5 0l1.134.992A4 4 0 0 1 13 15.19Z");
}

.ft5dv1b6b {
  fill: none;
}

.m0ira5ziq {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 21h8m-8 0H3v-5.81a4 4 0 0 1 1.366-3.01l1.134-.992a3.796 3.796 0 0 1 5 0l1.134.992A4 4 0 0 1 13 15.19zm0-14h.01M17 7h.01M17 11h.01M17 15h.01M9 9.875V7a4 4 0 0 1 4-4h4a4 4 0 0 1 4 4v14");
}

</style>
