<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nwkl24b8e"/><path class="qqrhd5bha"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollback-duocolor-round" /></template>
<style>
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

.qqrhd5bha {
  d: path("M21 20h-3a2 2 0 0 1-2-2v-2a2 2 0 0 0-2-2h-2a2 2 0 0 1-2-2v-2a2 2 0 0 0-2-2H3");
}

</style>
