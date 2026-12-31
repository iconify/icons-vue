<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i7gug6bcz"/><path class="d7mav1bib"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bluetooth-connected-duocolor" /></template>
<style>
.d7mav1bib {
  d: path("m8 8l7 7a1.414 1.414 0 0 1 0 2l-2 2c-.369.369-1 .369-1 0V5c0-.369.631-.369 1 0l2 2a1.414 1.414 0 0 1 0 2l-7 7");
}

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

</style>
