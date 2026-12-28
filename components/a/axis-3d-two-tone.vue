<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="beloslpzh"/><path class="byh3ombat"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:axis-3d-two-tone" /></template>
<style>
.beloslpzh {
  stroke-opacity: 0.4;
  d: path("M8 16L2 22M2 18L2 22L6 22");
}

.byh3ombat {
  d: path("M8 16L8 2M5 5L8 2L11 5M8 16L22 16M19 13L22 16L19 19");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
