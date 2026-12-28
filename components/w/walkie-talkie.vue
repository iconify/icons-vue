<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i8zkfl4om"/><path clip-rule="evenodd" class="fevhdnbry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:walkie-talkie" /></template>
<style>
.fevhdnbry {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M13.5 17.5C13.5 18.3285 12.8285 19 12 19C11.1716 19 10.5 18.3285 10.5 17.5C10.5 16.6716 11.1716 16 12 16C12.8285 16 13.5 16.6716 13.5 17.5Z");
  stroke: none;
}

.i8zkfl4om {
  d: path("M9 8L15 8C16.1046 8 17 8.8954 17 10L17 20C17 21.1046 16.1046 22 15 22L9 22C7.8954 22 7 21.1046 7 20L7 10C7 8.8954 7.8954 8 9 8ZM9 8L9 2M15 8L15 6M7 13L17 13");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
