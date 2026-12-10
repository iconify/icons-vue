<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="su9t5qbqy"/><path class="nm1j_m59p"/><path class="mm71im9oq"/><path class="i8vylwb1k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:ice-warning-duotone-thin" /></template>
<style>
.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.i8vylwb1k {
  d: path("M15 12v5m-2.5 0 5 -5");
}

.mm71im9oq {
  d: path("M9 10v5m-2.5 0 5 -5");
}

.nm1j_m59p {
  d: path("m12 2 9.5 16.5h-19Z");
}

.su9t5qbqy {
  fill: currentColor;
  d: path("m12 2 9.5 16.5h-19Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
