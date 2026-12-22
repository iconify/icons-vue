<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ue9_ewc7o"/><path class="wu_cr7mre"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-check-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.ue9_ewc7o {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 11v1.122a4 4 0 0 0-1.832 1.046l-.812.812a1 1 0 0 1-1.036.237a4.007 4.007 0 0 0-4.784 5.794V21H6a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2");
}

.wu_cr7mre {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.536 21H6a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v1M8 9V7a4 4 0 0 1 8 0v2m-1 9l2 2l4-4");
}

</style>
