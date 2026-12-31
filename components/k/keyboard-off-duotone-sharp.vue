<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="oxvpphbao"/><path class="h0qblubnx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyboard-off-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.h0qblubnx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18 19H3V4m7 1h11v11M6 12h.01M15 9h.01M18 9h.01M18 12h.01M8 15h6M2 3l19 19");
}

.oxvpphbao {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 19H3V5h1ZM10 5h11v11Z");
}

</style>
