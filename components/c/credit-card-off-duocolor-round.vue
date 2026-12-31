<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cl7qrcbzg"/><path class="zua1ymqxh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-off-duocolor-round" /></template>
<style>
.cl7qrcbzg {
  stroke-opacity: 0.4;
  d: path("M7 15h4M3 2l19 19");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.zua1ymqxh {
  d: path("M19.284 18.284A4 4 0 0 1 17 19H7a4 4 0 0 1-4-4V9c0-1.9 1.325-3.49 3.101-3.899M12 5h5a4 4 0 0 1 4 4v5M3 9h7m6 0h5");
}

</style>
