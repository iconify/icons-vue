<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xq6edhnei"/><path class="r21jxhxfq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:gift-card-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.r21jxhxfq {
  d: path("M3 5h18v14H3Z");
}

.xq6edhnei {
  stroke-opacity: 0.4;
  d: path("M12 12c-.5-1.5-1.5-3-3-3a2 2 0 1 0 0 4c1.5 0 2.5-.5 3-1m0 0c.5-1.5 1.5-3 3-3a2 2 0 1 1 0 4c-1.5 0-2.5-.5-3-1m-3 3l3-3l3 3");
}

</style>
