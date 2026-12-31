<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="cata5u4yj"/><path class="xzciy5b0n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:users-x-sharp-fill" /></template>
<style>
.cata5u4yj {
  d: path("M17.412 13.082L18.333 13.471C20.554 14.409 22 16.589 22 19L22 20C22 20.552 21.552 21 21 21L20 21M15.7071 2.7071L22.2929 9.2929M22.2929 2.7071L15.7071 9.2929");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.xzciy5b0n {
  fill: currentColor;
  d: path("M8 12L10 12C13.728 12 17 15.272 17 19L17 21C17 21.552 16.552 22 16 22L2 22C1.448 22 1 21.552 1 21L1 19C1 15.272 4.272 12 8 12ZM9 2C11.071 2 13 3.929 13 6C13 8.071 11.071 10 9 10C6.929 10 5 8.071 5 6C5 3.929 6.929 2 9 2Z");
  stroke: none;
}

</style>
