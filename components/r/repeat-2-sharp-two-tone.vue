<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tw4_h2b8v"/><path class="qhrmfdpgh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:repeat-2-sharp-two-tone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.qhrmfdpgh {
  d: path("M21.2929 17.7071L18 21L14.7071 17.7071M18 21L18 6L12 6");
}

.tw4_h2b8v {
  stroke-opacity: 0.4;
  d: path("M2.7071 6.2929L6 3L9.2929 6.2929M6 3L6 18L12 18");
}

</style>
