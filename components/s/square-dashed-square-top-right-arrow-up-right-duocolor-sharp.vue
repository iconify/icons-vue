<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="au5zr6b4y"/><path class="wa833t9kh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-dashed-square-top-right-arrow-up-right-duocolor-sharp" /></template>
<style>
.au5zr6b4y {
  stroke-opacity: 0.4;
  d: path("M12 3h9v9h-9ZM5 15h4v4m0-4l-6 6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wa833t9kh {
  d: path("M3 6V3h3m15 15v3h-3");
}

</style>
