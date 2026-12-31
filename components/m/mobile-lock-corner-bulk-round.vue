<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cddykybfy"/><path class="vg1w00b1m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-lock-corner-bulk-round" /></template>
<style>
.cddykybfy {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M14 7v5.672a1 1 0 0 1-.167.553a5 5 0 0 0-.835 2.501a1 1 0 0 1-.164.492a5 5 0 0 0-.759 1.891a5 5 0 0 0 .051 2.036c.096.413-.079.842-.436 1.07A4.9 4.9 0 0 1 9 22H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5h2a5 5 0 0 1 5 5");
}

.cuyn6tgcc {
  fill: currentColor;
}

.vg1w00b1m {
  d: path("M15 16.764V16a3 3 0 1 1 6 0v.764A3 3 0 0 1 19 22h-2a3 3 0 0 1-2-5.236M17 16h2a1 1 0 0 0-2 0");
}

</style>
