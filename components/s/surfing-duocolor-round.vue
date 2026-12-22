<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pjc7nwbke"/><path class="i7rb70akg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:surfing-duocolor-round" /></template>
<style>
.i7rb70akg {
  d: path("m12 9l-2 3l-3 4m3-4l4 1l1 3m-3-7l3 1h3m-6-1L9 8L6 9m-2 7h14M2 20c.5.5 1 1 2 1c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2c1 0 1.5-.5 2-1");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.pjc7nwbke {
  stroke-opacity: 0.4;
  d: path("M14 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
