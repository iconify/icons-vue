<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="d1uu8k--a"/><path class="fubjnnb6d"/><path class="cj4fh9wqb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:eighth-note-arrow-down-sharp-duotone" /></template>
<style>
.cj4fh9wqb {
  d: path("M18 14L18 21M14.7071 17.7071L18 21L21.2929 17.7071");
}

.d1uu8k--a {
  stroke-opacity: 0.4;
  d: path("M9 18L9 4C9 3.4477 9.4477 3 10 3C10.2652 3 10.5196 3.1054 10.7071 3.2929L15 7.5858L15 12");
}

.fubjnnb6d {
  fill: currentColor;
  d: path("M10 18C10 20.0711 8.0711 22 6 22C3.9289 22 2 20.0711 2 18C2 15.9289 3.9289 14 6 14C8.0711 14 10 15.9289 10 18Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
