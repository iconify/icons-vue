<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="xg-_i6biw"/><path class="p353dyq0m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-heart-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.p353dyq0m {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 17H9c-1.281 0-2.36.36-3 1l-1 1c-.738.738-2-.524-2-2V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v4.63m-3 5.12c-.75-1.5-3-1.5-3 0s3 3 3 3s3-1.5 3-3s-2.25-1.5-3 0");
}

.xg-_i6biw {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v4.755c-.4-.09-.809-.136-1.219-.135h-3.562c-3.003.006-5.357 2.35-5.219 5.38H9c-1.055 0-2.225.228-3 1l-1 1c-.738.738-2-.524-2-2Zm15 12.75s-3-1.5-3-3s2.25-1.5 3 0c.75-1.5 3-1.5 3 0s-3 3-3 3");
}

</style>
