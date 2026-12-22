<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fyiljkbeo"/><path class="qob83sbwn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-check-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.fyiljkbeo {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 10H6a3 3 0 1 1 0-6h12a3 3 0 1 1 0 6m-5.645 5a3.99 3.99 0 0 0-1.228 4.021V20H6a3 3 0 1 1 0-6h6.355Z");
}

.qob83sbwn {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h6a3 3 0 1 1 0 6H6a3 3 0 1 1 0-6zm-.873 16H6a3 3 0 1 1 0-6h6.355M7 7zm0 10zm8 1l2 2l4-4");
}

</style>
