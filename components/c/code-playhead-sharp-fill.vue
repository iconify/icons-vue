<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="xb8mxjjgv"/><path class="ttrpk-5ht"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:code-playhead-sharp-fill" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ttrpk-5ht {
  d: path("M6.2929 2.7071L2 7L6.2929 11.2929M17.7071 2.7071L22 7L17.7071 11.2929M1 18L6 18M12 18L23 18");
}

.xb8mxjjgv {
  fill: currentColor;
  d: path("M9 14C11.2091 14 13 15.7909 13 18C13 20.2091 11.2091 22 9 22C6.7909 22 5 20.2091 5 18C5 15.7909 6.7909 14 9 14Z");
  stroke: none;
}

</style>
