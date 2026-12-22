<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="m71e-ip1v"/><path class="bujmfl93n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-duotone" /></template>
<style>
.bujmfl93n {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21h18M4 21V7a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v14M8 21v-6a4 4 0 1 1 8 0v6");
}

.ft5dv1b6b {
  fill: none;
}

.m71e-ip1v {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 21V7a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v14Z");
}

</style>
