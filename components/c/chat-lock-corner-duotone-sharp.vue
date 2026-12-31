<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="xemhkobjc"/><path class="ibsv9zb0n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-lock-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ibsv9zb0n {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 17H7l-4 4V3h18v7.343M15 17h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

.xemhkobjc {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m7 17l-4 4V3h18v7.343h-.983a5.99 5.99 0 0 0-5.906 1.08a5.9 5.9 0 0 0-1.704 2.387a1 1 0 0 1-.227.345A4 4 0 0 0 11 17Z");
}

</style>
