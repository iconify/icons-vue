<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uo8dcmbzr"/><path class="hfnitnm1z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:database-lock-corner-duocolor" /></template>
<style>
.hfnitnm1z {
  d: path("M3 6c0 1.657 2.686 3 6 3s6-1.343 6-3s-2.686-3-6-3s-6 1.343-6 3m0 0v10c0 1.657 2.686 3 6 3c.643 0 1.262-.051 1.842-.144M15 10.343V6M3 11c0 1.657 2.686 3 6 3c1.052 0 2.041-.135 2.9-.373");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.uo8dcmbzr {
  stroke-opacity: 0.4;
  d: path("M15 18a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1Zm1-1v-1a2 2 0 1 1 4 0v1");
}

</style>
