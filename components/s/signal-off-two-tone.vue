<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="dvkvi8_wz"/><path class="ayo73pbzj"/><path class="jkj39jc3m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:signal-off-two-tone" /></template>
<style>
.ayo73pbzj {
  d: path("M2 2L22 22");
}

.dvkvi8_wz {
  stroke-opacity: 0.4;
  d: path("M7 20L7 16M12 20L12 12M17 20L17 17M17 11.3431L17 8M22 16.3431L22 4");
}

.jkj39jc3m {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 20C3 20.5523 2.5523 21 2 21C1.4477 21 1 20.5523 1 20C1 19.4477 1.4477 19 2 19C2.5523 19 3 19.4477 3 20Z");
  stroke: none;
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
