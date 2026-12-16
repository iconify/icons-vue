<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="wz6oijb0b"/><path clip-rule="evenodd" class="v1gtg2_el"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:laptop-record-sharp-fill" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.v1gtg2_el {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M18 3C20.7614 3 23 5.2386 23 8C23 10.7614 20.7614 13 18 13C15.2386 13 13 10.7614 13 8C13 5.2386 15.2386 3 18 3ZM18 6.5C17.1716 6.5 16.5 7.1716 16.5 8C16.5 8.8284 17.1716 9.5 18 9.5C18.8284 9.5 19.5 8.8284 19.5 8C19.5 7.1716 18.8284 6.5 18 6.5Z");
  stroke: none;
}

.wz6oijb0b {
  d: path("M4 16L4 4L11 4M2 16L22 16L22 20L2 20L2 16Z");
}

</style>
