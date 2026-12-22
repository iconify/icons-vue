<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zdo1hsb-u"/><path class="q318y08lb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-help-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.q318y08lb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.493 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4M4 6l4 4c.64.64 1.36 1 2 1h4c.64 0 1.36-.36 2-1l4-4m-4 10a2 2 0 1 1 2 2m0 3h.01");
}

.zdo1hsb-u {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 17V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4h-6.328A6 6 0 0 0 12 15.936a3.8 3.8 0 0 0 .282 1.551l.211.529V19H5a2 2 0 0 1-2-2");
}

</style>
