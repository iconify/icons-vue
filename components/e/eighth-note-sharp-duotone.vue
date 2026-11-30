<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="rf_ej3e6d"/><path class="sls3u_rek"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:eighth-note-sharp-duotone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.rf_ej3e6d {
  stroke-opacity: 0.4;
  d: path("M12 18L12 4C12 3.4477 12.4477 3 13 3C13.2652 3 13.5196 3.1054 13.7071 3.2929L18 7.5858L18 12");
}

.sls3u_rek {
  fill: currentColor;
  d: path("M13 18C13 20.0711 11.0711 22 9 22C6.9289 22 5 20.0711 5 18C5 15.9289 6.9289 14 9 14C11.0711 14 13 15.9289 13 18Z");
  stroke: none;
}

</style>
