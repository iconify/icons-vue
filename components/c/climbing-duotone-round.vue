<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="h9awd-him"/><path class="z342dubty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:climbing-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h9awd-him {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M11 5a1 1 0 1 1 2 0a1 1 0 0 1-2 0");
}

.z342dubty {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m11 10l-1 5l4-2l4 4m-8-2l-1 6m2-11h4l3-3m-7 3l-3 1l-2 3M18 3v18M11 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
