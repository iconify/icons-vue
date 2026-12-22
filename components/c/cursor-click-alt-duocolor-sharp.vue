<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="p8mqwqb3u"/><path class="d_5ke6biu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-click-alt-duocolor-sharp" /></template>
<style>
.d_5ke6biu {
  d: path("m11 11l9 3l-2 1l3 3l-3 3l-3-3l-1 2z");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.p8mqwqb3u {
  stroke-opacity: 0.4;
  d: path("M6 11H3m8-5V3M7 7L5 5m10 2l2-2M7 15l-2 2");
}

</style>
