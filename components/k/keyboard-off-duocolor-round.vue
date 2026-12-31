<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ez7lh1bvl"/><path class="mkotz80si"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-duocolor-round" /></template>
<style>
.ez7lh1bvl {
  stroke-opacity: 0.4;
  d: path("M8 15h6M2 3l19 19");
}

.mkotz80si {
  d: path("M17.899 18.899q-.435.1-.899.101H7a4 4 0 0 1-4-4V9c0-1.36.679-2.561 1.716-3.284M10 5h7a4 4 0 0 1 4 4v6q-.001.464-.101.899M6 12h.01M15 9h.01M18 9h.01M18 12h.01");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
