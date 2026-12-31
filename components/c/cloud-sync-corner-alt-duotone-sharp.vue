<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bn27n92fr"/><path class="wpic6qb5u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-sync-corner-alt-duotone-sharp" /></template>
<style>
.bn27n92fr {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m17.976 10.29l-.795.056l-.203.019l-.893.269a7.6 7.6 0 0 0-2.334 1.052l-.104.071l-.01.007a7.5 7.5 0 0 0-1.906 1.92l-.012.018l-.033.049A4 4 0 0 0 11 16v3H7A5 5 0 0 1 7 9c1.939-6.787 10.46-6.053 10.976 1.29");
}

.ft5dv1b6b {
  fill: none;
}

.wpic6qb5u {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 19H7A5 5 0 0 1 7 9c1.939-6.787 10.459-6.053 10.976 1.29M21 20a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

</style>
