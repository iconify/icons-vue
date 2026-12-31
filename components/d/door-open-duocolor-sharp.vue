<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z_ao2-ups"/><path class="qq0eftbbl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:door-open-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qq0eftbbl {
  d: path("m6 5l8-2v18H6zM3 21h11m4 0h3M14 5h4v16");
}

.z_ao2-ups {
  stroke-opacity: 0.4;
  d: path("M10 12h.01");
}

</style>
