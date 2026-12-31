<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_2chnegs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headset-off" /></template>
<style>
.j_2chnegs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 10a7 7 0 0 1 13.218-3.218M3 12a2 2 0 0 1 2-2h1a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2zm17.414-1.414c.362.362.586.862.586 1.414v3a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2m5 0v4a2 2 0 0 1-2 2h-6M3 22L22 3");
}

</style>
