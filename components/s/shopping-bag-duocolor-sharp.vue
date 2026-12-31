<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="e2nnx_z3t"/><path class="exdx4fgwp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-duocolor-sharp" /></template>
<style>
.e2nnx_z3t {
  stroke-opacity: 0.4;
  d: path("M8 7a4 4 0 1 1 8 0");
}

.exdx4fgwp {
  d: path("M5 7h14v14H5Z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
