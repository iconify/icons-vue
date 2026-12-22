<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="r730xlnkn"/><path class="wf5mbtb4i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-tracking-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.r730xlnkn {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 4h10c.855.002 1.661 1.324 2 2l1 2H4l1-2c.339-.676 1.145-1.998 2-2m10 17c-1.579-1.055-2.998-3.044-3-5a3 3 0 1 1 6 0c-.002 1.956-1.421 3.945-3 5");
}

.wf5mbtb4i {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 8v10a2 2 0 0 0 2 2h4.552M4 8l1-2c.613-1.226 1.387-2 2-2h10c.613 0 1.387.774 2 2l1 2M4 8h16m-3 13c-1.5-1-3-3-3-5a3 3 0 0 1 6 0c0 2-1.5 4-3 5m0-5h.01");
}

</style>
