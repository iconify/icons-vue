<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="mb9n3_-ii"/><path class="i60epny0h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:spinner-ring-duocolor-round" /></template>
<style>
.i60epny0h {
  d: path("M12 3a9 9 0 0 1 9 9");
}

.mb9n3_-ii {
  stroke-opacity: 0.4;
  d: path("M20.02 16.086A9 9 0 1 1 7.913 3.98");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
