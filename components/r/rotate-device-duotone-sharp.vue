<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="spiy5zblk"/><path class="vdkx7mbah"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rotate-device-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.spiy5zblk {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m14 6l4 4l-8 8l-4-4Z");
}

.vdkx7mbah {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 6l4 4l-8 8l-4-4zM3 11a9.01 9.01 0 0 1 4-7M3 4h4v4m14 5a9.01 9.01 0 0 1-4 7m4 0h-4v-4");
}

</style>
