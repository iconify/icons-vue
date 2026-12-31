<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="z3lg6lbvq"/><path class="q234chtxe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-network-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.q234chtxe {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8.667 11a2.667 2.667 0 0 1 0-5.333C10 1.667 16 2.333 16 7a2 2 0 1 1 0 4ZM4 20a1 1 0 1 0 2 0a1 1 0 0 0-2 0m7 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0m7 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0M5 19v-2a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v2m-7-8v8");
}

.z3lg6lbvq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M8.667 11a2.668 2.668 0 0 1-2.31-4a2.67 2.67 0 0 1 2.31-1.333C10 1.667 16 2.333 16 7a2 2 0 1 1 0 4ZM4 20a1 1 0 1 1 2 0a1 1 0 0 1-2 0m7 0a1 1 0 1 1 2 0a1 1 0 0 1-2 0m7 0a1 1 0 1 1 2 0a1 1 0 0 1-2 0");
}

</style>
