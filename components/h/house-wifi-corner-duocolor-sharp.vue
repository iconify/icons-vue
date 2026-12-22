<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wszhf93xl"/><path class="batr3bbds"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-wifi-corner-duocolor-sharp" /></template>
<style>
.batr3bbds {
  d: path("M11 21H4V10l8-7l6.744 5.901");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wszhf93xl {
  stroke-opacity: 0.4;
  d: path("M15 18a2.83 2.83 0 0 1 4 0m-6-3a6.4 6.4 0 0 1 8 0m-4 6h.01");
}

</style>
