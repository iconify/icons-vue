<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="suqhjkahc"/><path class="eulanobyr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-graduate-duocolor-sharp" /></template>
<style>
.eulanobyr {
  d: path("M8 8v1a4 4 0 1 0 8 0V8M4 21c0-2.21 3.582-4 8-4s8 1.79 8 4");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.suqhjkahc {
  stroke-opacity: 0.4;
  d: path("m12 3l8 3l-8 3l-8-3zm8 3v5");
}

</style>
