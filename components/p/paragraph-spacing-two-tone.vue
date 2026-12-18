<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wi8pyws4w"/><path class="e3ml2pbki"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:paragraph-spacing-two-tone" /></template>
<style>
.e3ml2pbki {
  d: path("M6 3L6 21M3 6L6 3L9 6M3 18L6 21L9 18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wi8pyws4w {
  stroke-opacity: 0.4;
  d: path("M13 3L21 3M13 7L17 7M13 17L21 17M13 21L17 21");
}

</style>
