<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mprzsbpwq"/><path class="hzrjngmwb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-warning-corner-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.hzrjngmwb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 19H3V5h18v6.535M3 5l6 6h6l6-6m-3 10v3m0 3h.01");
}

.mprzsbpwq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5h18v6.535h-1A3.96 3.96 0 0 0 18.208 11h-.414A3.986 3.986 0 0 0 14 15v4H3Z");
}

</style>
