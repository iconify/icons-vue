<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hko1ug_8l"/><path class="jrmqdhyqk"/><path class="fsymu9q7s"/><path class="gk2sjf0kf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:windsock-duotone-thin" /></template>
<style>
.fsymu9q7s {
  d: path("M8.5 6h6l6 6 -6 6h-6Z");
}

.gk2sjf0kf {
  d: path("M14.5 6v12");
}

.hko1ug_8l {
  fill: currentColor;
  d: path("M8.5 6h6l6 6 -6 6h-6Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.jrmqdhyqk {
  d: path("M5.5 3v18");
}

</style>
