<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="kfvf8rafh"/><path class="crfmaubrp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-circle-share-corner-duocolor-round" /></template>
<style>
.crfmaubrp {
  d: path("M11 20.887A8.9 8.9 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.873-5.125");
}

.kfvf8rafh {
  stroke-opacity: 0.4;
  d: path("M17 15h4v4m0-4l-6 6");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
