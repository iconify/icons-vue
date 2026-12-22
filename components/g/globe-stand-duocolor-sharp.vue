<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="b4ufokgvf"/><path class="h7wq2nbvt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:globe-stand-duocolor-sharp" /></template>
<style>
.b4ufokgvf {
  stroke-opacity: 0.4;
  d: path("M16.657 3.343A8 8 0 1 1 5.343 14.657M11 17v4m-4 0h8");
}

.h7wq2nbvt {
  d: path("M7 9a4 4 0 1 0 8 0a4 4 0 0 0-8 0");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
