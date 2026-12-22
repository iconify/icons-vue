<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vo1im_bxf"/><path class="zpg2smrtk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-help-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.vo1im_bxf {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m12.282 17.487l.916 2.293l-.696-.696l-.209.209L13 20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v4.083h-.963A6.002 6.002 0 0 0 12 15.936c-.015.53.081 1.058.281 1.549Z");
}

.zpg2smrtk {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 20H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v4.083M16 16a2 2 0 1 1 2 2m0 3h.01");
}

</style>
