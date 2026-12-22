<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="j-n41ibta"/><path class="iphg0tpov"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cards-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.iphg0tpov {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 8h11v13H3Zm7.214-5L21 5.157l-2.55 12.748");
}

.j-n41ibta {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 8h11v13H3Z");
}

</style>
