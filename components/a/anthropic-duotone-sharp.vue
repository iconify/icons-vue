<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="j4nd59qjn"/><path class="zed6xo-fk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:anthropic-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.j4nd59qjn {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5.25 14.75L9.15 5l3.9 9.75Z");
}

.zed6xo-fk {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14.85 5l5.6 14m-16.9 0l5.6-14l5.6 14m-9.5-4.25h7.8");
}

</style>
