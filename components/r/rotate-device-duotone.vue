<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="c4l7iti5x"/><path class="asb1zqb3a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rotate-device-duotone" /></template>
<style>
.asb1zqb3a {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 14l-3.2 3.2a1.13 1.13 0 0 1-1.6 0l-2.4-2.4a1.13 1.13 0 0 1 0-1.6l6.4-6.4a1.13 1.13 0 0 1 1.6 0l2.4 2.4a1.13 1.13 0 0 1 0 1.6zM3 11a9.01 9.01 0 0 1 4-7M3 4h4v4m14 5a9.01 9.01 0 0 1-4 7m4 0h-4v-4");
}

.c4l7iti5x {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10.8 17.2a1.13 1.13 0 0 1-1.6 0l-2.4-2.4a1.13 1.13 0 0 1 0-1.6l6.4-6.4a1.13 1.13 0 0 1 1.6 0l2.4 2.4a1.13 1.13 0 0 1 0 1.6Z");
}

.ft5dv1b6b {
  fill: none;
}

</style>
