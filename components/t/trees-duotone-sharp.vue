<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="akkj1bngg"/><path class="sfre7tbyk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trees-duotone-sharp" /></template>
<style>
.akkj1bngg {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m8 5l4 6h-2l3 6H3l3-6H4Z");
}

.ft5dv1b6b {
  fill: none;
}

.sfre7tbyk {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m8 5l4 6h-2l3 6H3l3-6H4zm0 12v4m6-15l2-3l5 7h-3l3 7h-4m0 0v4");
}

</style>
