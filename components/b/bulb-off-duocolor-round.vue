<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="gdlj_ii_n"/><path class="t2wn8nb6y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bulb-off-duocolor-round" /></template>
<style>
.gdlj_ii_n {
  stroke-opacity: 0.4;
  d: path("M9 21h6M3 2l19 19");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.t2wn8nb6y {
  d: path("M15.218 14.218c-.137.274-.218.535-.218.782v1a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-1c0-1.5-3-3.5-3-6c0-1.144.32-2.214.876-3.124m3.381-2.619A6 6 0 0 1 18 9c0 .563-.152 1.1-.388 1.612");
}

</style>
