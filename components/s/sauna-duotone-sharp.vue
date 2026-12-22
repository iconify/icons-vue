<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ziew498dj"/><path class="go6kgcz3v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sauna-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.go6kgcz3v {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m7 10l-2 5h8l2 6M7 10l3 2M7 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0M3 19h7m5-9q1.334-1.5 0-3t0-3m5 6q1.334-1.5 0-3t0-3");
}

.ziew498dj {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 5a1 1 0 1 1 2 0a1 1 0 0 1-2 0");
}

</style>
