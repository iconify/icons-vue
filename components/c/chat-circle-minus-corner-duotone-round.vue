<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fd8m3bccx"/><path class="l70anzbts"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-circle-minus-corner-duotone-round" /></template>
<style>
.fd8m3bccx {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M15 13a3.99 3.99 0 0 0-4 4.206c.034.726.268 1.429.677 2.03a1 1 0 0 1 .125.853a1.2 1.2 0 0 0-.045.485l.041.368A8.9 8.9 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.889-3Z");
}

.ft5dv1b6b {
  fill: none;
}

.l70anzbts {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.735 20.94A8.9 8.9 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.892-3.034M15 17h6");
}

</style>
