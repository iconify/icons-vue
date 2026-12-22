<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="y-s360h1m"/><path class="psbeumblf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-off-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.psbeumblf {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 10l7-7M9.128 11.128a5 5 0 1 0 3.745 3.745M16 8l2 2m1-5l2 2M2 4l18 18");
}

.y-s360h1m {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12.872 14.872a5 5 0 1 1-3.744-3.744Z");
}

</style>
