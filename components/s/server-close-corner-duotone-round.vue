<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lgyngdlcl"/><path class="uf54thb0j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-close-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.lgyngdlcl {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 10H6a3 3 0 1 1 0-6h12a3 3 0 1 1 0 6m-6 10H6a3 3 0 1 1 0-6h6.128v.975A4 4 0 0 0 12 16.019Z");
}

.uf54thb0j {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h6a3 3 0 1 1 0 6H6a3 3 0 1 1 0-6zm0 16H6a3 3 0 1 1 0-6h6.128M7 7zm0 10zm9-1l4 4m0-4l-4 4");
}

</style>
