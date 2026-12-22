<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="si4974b5i"/><path class="zl2i5ccrn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-warning-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.si4974b5i {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v3.535h-1A4 4 0 0 0 14 15v5H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

.zl2i5ccrn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v3.535M18 15v3m0 3h.01");
}

</style>
