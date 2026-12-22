<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="a0_yhxbbo"/><path class="nrmwo3fdj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inbox-duotone-round" /></template>
<style>
.a0_yhxbbo {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 12h3c1.041 0 2.236.237 3 1s1.959 1 3 1s2.236-.237 3-1s1.959-1 3-1h3v4a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z");
}

.ft5dv1b6b {
  fill: none;
}

.nrmwo3fdj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 12l2-6c.5-1.5 1.5-2 3-2h8c1.5 0 2.5.5 3 2l2 6v4a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4zm0 0h3c1.28 0 2.36.36 3 1s1.72 1 3 1s2.36-.36 3-1s1.72-1 3-1h3");
}

</style>
