<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k-kbzu_uc"/><path class="gmcin0kad"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:door-open-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gmcin0kad {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 21H6V8.123a4 4 0 0 1 3.03-3.88l4-1A.78.78 0 0 1 14 4zM3 21h11m4 0h3M14 5a4 4 0 0 1 4 4v12m-8-9h.01");
}

.k-kbzu_uc {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M14 21H6V8.123a4 4 0 0 1 3.03-3.88l4-1A.78.78 0 0 1 14 4Z");
}

</style>
