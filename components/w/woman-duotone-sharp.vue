<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hhzufn3qa"/><path class="w4su17bxc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:woman-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hhzufn3qa {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 5a2 2 0 1 1 3.999-.001A2 2 0 0 1 10 5m3 5l4 7h-3v4h-4v-4H7l4-7Z");
}

.w4su17bxc {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 10h2l4 7h-3v4h-4v-4H7zm-1-5a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

</style>
