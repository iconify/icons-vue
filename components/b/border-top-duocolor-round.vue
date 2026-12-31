<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="yvixy-6_p"/><path class="cs0io1flr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:border-top-duocolor-round" /></template>
<style>
.cs0io1flr {
  d: path("M3 7h.01M21 7h-.01M3 12h.01M21 12h-.01M3 17h.01M21 17h-.01M3 21h.01M7 21h.01M12 21h.01M17 21h.01M21 21h-.01M12 7h.01M7 12h.01M12 12h.01M17 12h.01M12 17h.01");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.yvixy-6_p {
  stroke-opacity: 0.4;
  d: path("M3 3h18");
}

</style>
