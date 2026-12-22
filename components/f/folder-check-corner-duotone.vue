<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="arxv30bxz"/><path class="xm034z1oj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-check-corner-duotone" /></template>
<style>
.arxv30bxz {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v4c-.191 0-.383 0-.571.036l-.019.003a4 4 0 0 0-2.242 1.129l-.812.812a1 1 0 0 1-1.036.237a4.007 4.007 0 0 0-5.193 4.803V20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

.ft5dv1b6b {
  fill: none;
}

.xm034z1oj {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.127 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v4m-6 6l2 2l4-4");
}

</style>
