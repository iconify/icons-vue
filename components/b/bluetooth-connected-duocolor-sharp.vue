<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i7gug6bcz"/><path class="rka5hxldy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bluetooth-connected-duocolor-sharp" /></template>
<style>
.i7gug6bcz {
  stroke-opacity: 0.4;
  d: path("M3 12h3m12 0h3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rka5hxldy {
  d: path("m8 8l8 8l-4 4V4l4 4l-8 8");
}

</style>
