<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="s2v04acxq"/><path class="le26smbfe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-plus-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.le26smbfe {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H8a4 4 0 0 1-4-4v-5.185a4 4 0 0 1 1.366-3.01l4-3.5a4 4 0 0 1 5.268 0l4 3.5a4 4 0 0 1 1.253 2.065M15 18h6m-3-3v6");
}

.s2v04acxq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 11.815a4 4 0 0 1 1.366-3.01l4-3.5a4 4 0 0 1 5.268 0l4 3.5a4 4 0 0 1 1.253 2.065l-.958.232a4.004 4.004 0 0 0-4.695 2.533a1 1 0 0 1-.599.599a4.01 4.01 0 0 0-2.1 5.778V21H8a4 4 0 0 1-4-4Z");
}

</style>
