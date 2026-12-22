<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="r7j9zzbfk"/><path class="r3yep8gbg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:spinner-track-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.r3yep8gbg {
  d: path("M21 12a9 9 0 1 1-9-9");
}

.r7j9zzbfk {
  stroke-opacity: 0.4;
  d: path("M16.086 3.98a9 9 0 0 1 3.933 3.934");
}

</style>
