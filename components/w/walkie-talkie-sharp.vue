<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="cweipxmob"/><path clip-rule="evenodd" class="fevhdnbry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:walkie-talkie-sharp" /></template>
<style>
.cweipxmob {
  d: path("M7 8L17 8L17 22L7 22ZM9 8L9 1M15 8L15 5M7 13L17 13");
}

.fevhdnbry {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M13.5 17.5C13.5 18.3285 12.8285 19 12 19C11.1716 19 10.5 18.3285 10.5 17.5C10.5 16.6716 11.1716 16 12 16C12.8285 16 13.5 16.6716 13.5 17.5Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
