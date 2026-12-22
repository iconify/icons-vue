<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s7epiibhq"/><path class="f6k2e1bqm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-percent-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f6k2e1bqm {
  d: path("M15.707 21.707a.999.999 0 1 1-1.414-1.414l6-6a.999.999 0 1 1 1.414 1.414ZM15.01 14a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2Zm5.98 8a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2Z");
}

.s7epiibhq {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.659 2.247l8 7a1.002 1.002 0 0 1-.331 1.698l-2.883 1a1 1 0 0 1-.328.055H15a2.99 2.99 0 0 0-3 3v6a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V10c0-.288.124-.563.341-.753l8-7c.378-.329.94-.329 1.318 0");
}

</style>
