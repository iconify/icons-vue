<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="dq43crubv"/><path class="fxybhwktt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-check-corner-duotone-round" /></template>
<style>
.dq43crubv {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19.909 12.146a4 4 0 0 0-1.741 1.022l-.812.812a1 1 0 0 1-1.036.237a4.007 4.007 0 0 0-4.784 5.794V21H8a4 4 0 0 1-4-4v-4a4 4 0 0 1 4-4h8a4.01 4.01 0 0 1 3.909 3.146");
}

.ft5dv1b6b {
  fill: none;
}

.fxybhwktt {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.536 21H8a4 4 0 0 1-4-4v-4a4 4 0 0 1 4-4h8a4 4 0 0 1 3.91 3.152M8 9V7a4 4 0 0 1 8 0v2m-1 9l2 2l4-4");
}

</style>
