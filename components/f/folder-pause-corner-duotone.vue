<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="f_vg0lbhe"/><path class="nfcwiyubb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-pause-corner-duotone" /></template>
<style>
.f_vg0lbhe {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v3.12a4 4 0 0 0-1-.12h-4a4 4 0 0 0-4 4v5H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

.ft5dv1b6b {
  fill: none;
}

.nfcwiyubb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v3m-5 4v6m4-6v6");
}

</style>
