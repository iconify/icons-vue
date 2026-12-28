<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ba2jkfi8e"/><path class="gu15-ccsi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:dimensions-duotone" /></template>
<style>
.ba2jkfi8e {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 13C9 10.7909 10.7909 9 13 9L19 9C21.2091 9 23 10.7909 23 13L23 19C23 21.2091 21.2091 23 19 23L13 23C10.7909 23 9 21.2091 9 19Z");
  stroke: none;
}

.gu15-ccsi {
  d: path("M10 4L22 4M4 10L4 22M2 10L6 10M2 22L6 22M10 2L10 6M22 2L22 6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
