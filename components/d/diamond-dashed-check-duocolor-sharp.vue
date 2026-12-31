<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="k8s1leb8y"/><path class="wkwu66byn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-dashed-check-duocolor-sharp" /></template>
<style>
.k8s1leb8y {
  stroke-opacity: 0.4;
  d: path("m9 12l2 2l4-4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wkwu66byn {
  d: path("M10.5 3.5L12 2l1.5 1.5m2.864 2.864l1.272 1.272M20.5 10.5L22 12l-1.5 1.5m-2.864 2.864l-1.272 1.272M13.5 20.5L12 22l-1.5-1.5m-2.864-2.864l-1.272-1.272M3.5 13.5L2 12l1.5-1.5m2.864-2.864l1.272-1.272");
}

</style>
