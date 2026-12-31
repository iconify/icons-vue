<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ut1zoqbwr"/><path class="d_7zbwzzv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:password-duocolor-round" /></template>
<style>
.d_7zbwzzv {
  d: path("M7 5v8M4 7l6 4m0-4l-6 4m13-6v8m-3-6l6 4m0-4l-6 4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ut1zoqbwr {
  stroke-opacity: 0.4;
  d: path("M3 19h18");
}

</style>
