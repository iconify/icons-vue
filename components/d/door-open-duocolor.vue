<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z_ao2-ups"/><path class="eas1ufxun"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:door-open-duocolor" /></template>
<style>
.eas1ufxun {
  d: path("M14 21H6V6.562a2 2 0 0 1 1.515-1.94l5.515-1.38A.78.78 0 0 1 14 4zM3 21h11m4 0h3M14 5h2a2 2 0 0 1 2 2v14");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.z_ao2-ups {
  stroke-opacity: 0.4;
  d: path("M10 12h.01");
}

</style>
