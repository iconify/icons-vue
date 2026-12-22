<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="xh570i2le"/><path class="fad5i2bky"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-plus-corner-duotone-round" /></template>
<style>
.fad5i2bky {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v2.127M4 9h16M8 3v2m8-2v2m-1 13h6m-3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

.xh570i2le {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 9v2.127h-.975a4.004 4.004 0 0 0-4.791 2.508a1 1 0 0 1-.599.599a4.01 4.01 0 0 0-2.1 5.778V21H8a4 4 0 0 1-4-4V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4");
}

</style>
