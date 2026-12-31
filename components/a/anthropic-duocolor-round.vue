<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="t6kga_bie"/><path class="vjx-r52jh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:anthropic-duocolor-round" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.t6kga_bie {
  stroke-opacity: 0.4;
  d: path("m3.55 19l5.6-14l5.6 14m-9.5-4.25h7.8");
}

.vjx-r52jh {
  d: path("m14.85 5l5.6 14");
}

</style>
