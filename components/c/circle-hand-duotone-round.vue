<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="h0yws1b7g"/><path class="ywbjl_7la"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-hand-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h0yws1b7g {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 21a9 9 0 0 1-9-9a9 9 0 0 1 9-9a9 9 0 0 1 9 9a9 9 0 0 1-9 9m4-9h-6v5h3a3 3 0 0 0 3-3Z");
}

.ywbjl_7la {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 12a9 9 0 1 0 18 0a9 9 0 0 0-18 0m7 0h6v2a3 3 0 0 1-3 3h-3Zm0 5l-3-3m3-2V8m3 4V7m3 5V9");
}

</style>
