<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="r25k2ebne"/><path class="j598zlbvt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:american-football-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.j598zlbvt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 3h5a2 2 0 0 1 2 2v5c0 6.075-4.925 11-11 11H5a2 2 0 0 1-2-2v-5C3 7.925 7.925 3 14 3m0 0l7 7M3 14l7 7m-1-6l6-6m-6 3l3 3m0-6l3 3");
}

.r25k2ebne {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 3a2 2 0 0 1 2 2v5c0 6.075-4.925 11-11 11H5a2 2 0 0 1-2-2v-5C3 7.925 7.925 3 14 3Z");
}

</style>
