<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qbkukry9m"/><path class="dkcu1pbmi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pants-duocolor-sharp" /></template>
<style>
.dkcu1pbmi {
  d: path("m18 7l2 14h-6l-2-9l-2 9H4L6 7");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qbkukry9m {
  stroke-opacity: 0.4;
  d: path("M6 7V3h12v4M6 7h12");
}

</style>
