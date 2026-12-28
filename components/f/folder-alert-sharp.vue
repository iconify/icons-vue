<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="a_8do-bna"/><path class="n_d8r-bve"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:folder-alert-sharp" /></template>
<style>
.a_8do-bna {
  d: path("M11 20L3 20L3 4L9.5 4L12 6.5L21 6.5L21 11M18 13L18 17");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.n_d8r-bve {
  fill: currentColor;
  d: path("M18 19C18.5523 19 19 19.4477 19 20C19 20.5523 18.5523 21 18 21C17.4477 21 17 20.5523 17 20C17 19.4477 17.4477 19 18 19Z");
  stroke: none;
}

</style>
