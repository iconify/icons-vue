<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdo8k9b_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:excavator-round" /></template>
<style>
.qdo8k9b_c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 18a2 2 0 0 1 2-2h8a2 2 0 1 1 0 4H5a2 2 0 0 1-2-2m3-2V9.5A1.5 1.5 0 0 1 7.5 8h.672a2 2 0 0 1 1.414.586l2.828 2.828A2 2 0 0 1 13 12.828V16m-7-4h6m1 1l2.298-6.127a1.288 1.288 0 0 1 2.116-.459l3 3A2 2 0 0 1 21 10.828V14a1 1 0 0 1-1 1h-.382a1 1 0 0 1-.894-.553L18 13");
}

</style>
