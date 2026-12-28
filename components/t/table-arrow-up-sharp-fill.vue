<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="lncm_1bub"/><path class="dla-nwb7i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:table-arrow-up-sharp-fill" /></template>
<style>
.dla-nwb7i {
  d: path("M12 21L3 21L3 3L21 3L21 12M3 9L21 9M3 15L12 15M9 9L9 21M18 22L18 15M14.7071 18.2929L18 15L21.2929 18.2929");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.lncm_1bub {
  fill: currentColor;
  d: path("M3 3L21 3L21 9L3 9Z");
  stroke: none;
}

</style>
