<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="palwwpbqi"/><path class="rt_evyb-j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-lock-corner-duocolor-sharp" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.palwwpbqi {
  stroke-opacity: 0.4;
  d: path("M15 17h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

.rt_evyb-j {
  d: path("M11 20H3V4h7l2 2h9v4.343");
}

</style>
