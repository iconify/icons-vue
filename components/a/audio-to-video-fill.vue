<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path clip-rule="evenodd" class="teikzez-d"/><path class="j8ea4hbhg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:audio-to-video-fill" /></template>
<style>
.j8ea4hbhg {
  d: path("M2 3.5L2 5.5M6 2L6 7M10 3.5L10 5.5");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.teikzez-d {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M13 5C13 4.4477 13.4477 4 14 4L19 4C21.2091 4 23 5.7909 23 8L23 19C23 21.2091 21.2091 23 19 23L8 23C5.7909 23 4 21.2091 4 19L4 11C4 10.4477 4.4477 10 5 10L8.6 10C11.0301 10 13 8.0301 13 5.6L13 5ZM11 11.27L11 15.73C11 16.33 11.6106 16.7 12.0813 16.38L15.8339 13.83C16.0554 13.68 16.0554 13.32 15.8339 13.17L12.0813 10.62C11.6106 10.3 11 10.67 11 11.27Z");
  stroke: none;
}

</style>
