<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nwkl24b8e"/><path class="k5udjob7w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollback-duocolor" /></template>
<style>
.k5udjob7w {
  d: path("M21 20h-4a1 1 0 0 1-1-1v-4a1 1 0 0 0-1-1h-4a1 1 0 0 1-1-1V9a1 1 0 0 0-1-1H3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.nwkl24b8e {
  stroke-opacity: 0.4;
  d: path("M6 5L3 8l3 3");
}

</style>
