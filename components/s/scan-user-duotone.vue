<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="kjya-r27n"/><path class="ffwdestiw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:scan-user-duotone" /></template>
<style>
.ffwdestiw {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 7V5a2 2 0 0 1 2-2h2m10 0h2a2 2 0 0 1 2 2v2m0 10v2a2 2 0 0 1-2 2h-2M7 21H5a2 2 0 0 1-2-2v-2m6-8a3 3 0 1 0 6 0a3 3 0 0 0-6 0m-2 8a7.25 7.25 0 0 1 10 0");
}

.ft5dv1b6b {
  fill: none;
}

.kjya-r27n {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M9 9a3 3 0 1 1 6 0a3 3 0 0 1-6 0m-2 8a7.25 7.25 0 0 1 10 0Z");
}

</style>
