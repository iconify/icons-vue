<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ximnqebts"/><path class="b-xdxwbbc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layers-minus-duocolor-sharp" /></template>
<style>
.b-xdxwbbc {
  d: path("m8 6l4-2l8 4l-8 4l-8-4zm-4 6l8 4m-8 0l8 4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ximnqebts {
  stroke-opacity: 0.4;
  d: path("M15 18h6");
}

</style>
