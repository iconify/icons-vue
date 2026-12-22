<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ku-h1fa8e"/><path class="ux5qzfb5c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-warning-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ku-h1fa8e {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 17V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4.535h-1A3.96 3.96 0 0 0 18.208 11h-.414A3.986 3.986 0 0 0 14 15v4H5a2 2 0 0 1-2-2");
}

.ux5qzfb5c {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v4.535M4 6l4 4c.64.64 1.36 1 2 1h4c.64 0 1.36-.36 2-1l4-4m-2 9v3m0 3h.01");
}

</style>
