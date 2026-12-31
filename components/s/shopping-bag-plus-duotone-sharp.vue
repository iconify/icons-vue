<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="thcrc-6ij"/><path class="vmjf5dbhm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-plus-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.thcrc-6ij {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 7h14v14H5Z");
}

.vmjf5dbhm {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 7h14v14H5Zm3 0a4 4 0 1 1 8 0m-7 7h6m-3-3v6");
}

</style>
