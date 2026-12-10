<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="vae188bne"/><path class="xe9zogbhf"/><path class="i3gcam9kv"/><path class="z8g2jgblp"/><path class="i2d6zlxfp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:holiday-apartment-duotone-bold" /></template>
<style>
.i2d6zlxfp {
  d: path("M12.5 15H16v3h-3.5Z");
}

.i3gcam9kv {
  d: path("M5 5a2 2 0 0 1 2 -2h10a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2H7a2 2 0 0 1 -2 -2Z");
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

.vae188bne {
  fill: currentColor;
  d: path("M5 5a2 2 0 0 1 2 -2h10a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2H7a2 2 0 0 1 -2 -2Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

.xe9zogbhf {
  fill: currentColor;
  d: path("M12.5 15H16v3h-3.5Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

.z8g2jgblp {
  d: path("M5 12h14");
}

</style>
