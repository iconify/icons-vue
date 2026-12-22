<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rbjq20bia"/><path class="quy1qt43i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-help-corner-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.quy1qt43i {
  d: path("M13 20H4V4h16v6.083");
}

.rbjq20bia {
  stroke-opacity: 0.4;
  d: path("M16 16a2 2 0 1 1 2 2m0 3h.01");
}

</style>
