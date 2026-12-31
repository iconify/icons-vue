<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z6mu33b_w"/><path class="c1jmj7prc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-star-corner-duocolor-sharp" /></template>
<style>
.c1jmj7prc {
  d: path("M9.693 20.79C6.734 18.728 3 14.831 3 10a7 7 0 1 1 14 0q0 .599-.074 1.177M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.z6mu33b_w {
  stroke-opacity: 0.4;
  d: path("m18 15.3l.9 1.8l2.1.3l-1.5 1.5l.3 1.8l-1.8-.9l-1.8.9l.3-1.8l-1.5-1.5l2.1-.3Z");
}

</style>
