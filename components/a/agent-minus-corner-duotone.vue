<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pl7nv-bno"/><path class="qlhdt13vx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-minus-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.pl7nv-bno {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 6c-1.005.002-2.998 1.995-3 3c-.002-1.005-1.995-2.998-3-3c1.005-.002 2.998-1.995 3-3c.002 1.005 1.995 2.998 3 3m3 7a3.998 3.998 0 0 0-2.645 7v1H5a2 2 0 0 1-2-2v-6a2 2 0 0 1 2-2h8c1.104 0 1.999.896 2 2");
}

.qlhdt13vx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.355 21H5a2 2 0 0 1-2-2v-6a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2m-6-2V9m-2 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m6 14h6");
}

</style>
