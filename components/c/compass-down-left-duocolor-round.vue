<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="dgdkzmwvk"/><path class="a-jg4ubpk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:compass-down-left-duocolor-round" /></template>
<style>
.a-jg4ubpk {
  d: path("M3 12a9 9 0 1 0 18 0a9 9 0 0 0-18 0m9-9v2m9 7h-2m-7 9v-2m-9-7h2");
}

.dgdkzmwvk {
  stroke-opacity: 0.4;
  d: path("m15 13l-5 1l1-5");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
