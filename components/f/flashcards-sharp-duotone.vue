<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zavsp1qci"/><path class="hb8tftb5e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:flashcards-sharp-duotone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.hb8tftb5e {
  fill: currentColor;
  d: path("M15 14.5L15 22C15 22.5523 14.5523 23 14 23L2 23C1.4477 23 1 22.5523 1 22L1 7C1 6.4477 1.4477 6 2 6L14 6C14.5523 6 15 6.4477 15 7L15 14.5Z");
  stroke: none;
}

.zavsp1qci {
  stroke-opacity: 0.4;
  d: path("M10.3038 2.9897L10.5505 2L22 4.8547L18.3712 19.4091");
}

</style>
