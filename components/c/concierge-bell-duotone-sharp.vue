<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="i_7ct-nqv"/><path class="f0tn1f7ao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:concierge-bell-duotone-sharp" /></template>
<style>
.f0tn1f7ao {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 16a8 8 0 1 1 16 0M3 16h18v4H3Zm9-8V4m-2 0h4M3 7a10.8 10.8 0 0 1 3-3m12 0a10.8 10.8 0 0 1 3 3");
}

.ft5dv1b6b {
  fill: none;
}

.i_7ct-nqv {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 16a8 8 0 0 1 16 0h1v4H3v-4Z");
}

</style>
