<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="n6sq3ipzg"/><path class="su25okxce"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-down-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.n6sq3ipzg {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 10h3a.414.414 0 0 1 .293.707l-2.586 2.586a1 1 0 0 1-1.414 0l-2.586-2.586A.415.415 0 0 1 9 10Z");
}

.su25okxce {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 10h3c.369 0 .554.446.293.707l-2.586 2.586a1 1 0 0 1-1.414 0l-2.586-2.586A.414.414 0 0 1 9 10z");
}

</style>
