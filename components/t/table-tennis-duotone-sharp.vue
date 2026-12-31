<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="p0fzkgbuh"/><path class="j-phcpboj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:table-tennis-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.j-phcpboj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 16a6.708 6.708 0 1 1 3-3l5 5l-3 3zm3-9l-9 9M19 4a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

.p0fzkgbuh {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 4a1 1 0 1 1 2 0a1 1 0 0 1-2 0m-6 12a6.709 6.709 0 1 1 3-3l5 5l-3 3Z");
}

</style>
