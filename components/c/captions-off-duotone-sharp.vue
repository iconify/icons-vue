<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="kg0x_qbrl"/><path class="ko3mt3v7z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:captions-off-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.kg0x_qbrl {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 19H3V5h2ZM11 5h10v10Z");
}

.ko3mt3v7z {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M19 19H3V5h2m6 0h10v10M7 10h3m-3 4h2M2 2l20 20");
}

</style>
