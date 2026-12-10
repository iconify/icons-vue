<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="d1dzqebry"/><path class="o3ru9nfll"/><path class="ou7yjlb1b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:toothbrush-outline-bold" /></template>
<style>
.d1dzqebry {
  d: path("M4 20 15 9");
}

.o3ru9nfll {
  d: path("m13 7 4 -4 4 4 -4 4Z");
}

.ou7yjlb1b {
  d: path("m15 5 4 4");
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

</style>
