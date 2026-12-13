<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="zhxxvbc_n"/><path class="nkm-8xh2m"/><path class="vipruc3fv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:sunrise-sharp-duotone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.nkm-8xh2m {
  stroke-opacity: 0.4;
  d: path("M1 18L4.5 18M19.5 18L23 18M4.2218 10.2218L6.6967 12.6967M19.7782 10.2218L17.3033 12.6967M1 22L23 22");
}

.vipruc3fv {
  d: path("M12 10L12 2M8.2071 5.7929L12 2L15.7929 5.7929");
}

.zhxxvbc_n {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6.5 19V18C6.5 14.9624 8.9624 12.5 12 12.5C15.0376 12.5 17.5 14.9624 17.5 18V19Z");
  stroke: none;
}

</style>
