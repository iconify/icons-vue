<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="v0dl447bq"/><path class="yw0t5dyvz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:list-search-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.v0dl447bq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M14 13a2.828 2.828 0 1 1 4 4a2.828 2.828 0 1 1-4-4");
}

.yw0t5dyvz {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 6h11M3 11h6m-6 5h6m5-3a2.828 2.828 0 1 1 4 4a2.828 2.828 0 0 1-4-4m4 4l2 2");
}

</style>
