<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jgz63pu1m"/><path class="c3nnr7b3i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:drop-shadow-duocolor-sharp" /></template>
<style>
.c3nnr7b3i {
  d: path("M3 3h14v14H3Z");
}

.jgz63pu1m {
  stroke-opacity: 0.4;
  d: path("M17 7h4v14H7v-4m0 1h10a1 1 0 0 0 1-1V7M7 19h11a1 1 0 0 0 1-1V7M7.5 20H19a1 1 0 0 0 1-1V7.5");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
