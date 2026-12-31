<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gxz2u2b3g"/><path class="kf3b8wb8x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:desk-lamp-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gxz2u2b3g {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 4l7 3l-7 7l-3-7Z");
}

.kf3b8wb8x {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m10 7l3-3l7 3l-7 7zM8 21l-3-8l5-6M4 21h9");
}

</style>
