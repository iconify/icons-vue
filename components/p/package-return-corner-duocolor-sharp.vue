<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="juylqzbko"/><path class="hy3nw5bpv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-duocolor-sharp" /></template>
<style>
.hy3nw5bpv {
  d: path("M4 8v12h6.127M20 11V8M4 8l2-4h12l2 4M4 8h16");
}

.juylqzbko {
  stroke-opacity: 0.4;
  d: path("M21 15v3h-7m3-3l-3 3l3 3");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
