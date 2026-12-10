<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="su9t5qbqy"/><path class="nm1j_m59p"/><path class="wcux9_bhq"/><path class="ueb1r-kly"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:wind-warning-duotone-thin" /></template>
<style>
.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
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

.ueb1r-kly {
  d: path("M5 15.5h14");
}

.wcux9_bhq {
  d: path("M7 11.5h10");
}

</style>
