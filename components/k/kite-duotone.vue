<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="l0znwbckl"/><path class="tqzh9vb_h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:kite-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.l0znwbckl {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m17 13l-4.293 4.293a1 1 0 0 1-1.414 0L3.707 9.707a.82.82 0 0 1 .125-1.262l7.613-5.075a1 1 0 0 1 1.11 0l7.613 5.075a.822.822 0 0 1 .125 1.262Z");
}

.tqzh9vb_h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m17 13l-4.293 4.293a1 1 0 0 1-1.414 0L3.707 9.707a.82.82 0 0 1 .125-1.262l7.613-5.075a1 1 0 0 1 1.11 0l7.613 5.075a.82.82 0 0 1 .125 1.262zm-5-9v13M4 9h16m-8 9c0 3 5 3 7 3");
}

</style>
