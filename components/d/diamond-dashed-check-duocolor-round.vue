<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="k8s1leb8y"/><path class="kq9jceikc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-dashed-check-duocolor-round" /></template>
<style>
.k8s1leb8y {
  stroke-opacity: 0.4;
  d: path("m9 12l2 2l4-4");
}

.kq9jceikc {
  d: path("M10.147 3.183a4.24 4.24 0 0 1 3.706 0m3.01 2.68l1.273 1.273m2.68 3.01a4.24 4.24 0 0 1 0 3.707m-2.68 3.01l-1.272 1.273m-3.01 2.68a4.24 4.24 0 0 1-3.707 0m-3.01-2.68l-1.273-1.272m-2.68-3.01a4.24 4.24 0 0 1 0-3.707m2.68-3.01l1.272-1.273");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
