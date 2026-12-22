<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zas2ej4ko"/><path class="uus91hnkt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-off-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uus91hnkt {
  d: path("m14 10l7-7M9.128 11.128a5 5 0 1 0 3.745 3.745");
}

.zas2ej4ko {
  stroke-opacity: 0.4;
  d: path("m16 8l2 2m1-5l2 2M2 4l18 18");
}

</style>
