<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="n6gkuzbco"/><path class="eiamo3iyo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-minus-corner-duotone-sharp" /></template>
<style>
.eiamo3iyo {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.126 19H3V5h18v8M3 9h18M7 15h4m4 2h6");
}

.ft5dv1b6b {
  fill: none;
}

.n6gkuzbco {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 13h-6a3.997 3.997 0 0 0-3.874 5.018V19H3V5h18Z");
}

</style>
