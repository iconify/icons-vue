<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="wk-u_1q-j"/><path class="jn9on2oqi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.jn9on2oqi {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 6l7.103 2.368a.828.828 0 0 1 .108 1.526l-5.615 2.808a2 2 0 0 0-.894.894l-2.808 5.615a.828.828 0 0 1-1.526-.108L3.632 4.897a1 1 0 0 1 1.265-1.265z");
}

.wk-u_1q-j {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19.103 8.368a.827.827 0 0 1 .108 1.526l-5.615 2.808a2 2 0 0 0-.894.894l-2.808 5.615a.826.826 0 0 1-1.526-.108L3.632 4.897a1.001 1.001 0 0 1 1.265-1.265Z");
}

</style>
