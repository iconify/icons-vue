<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lqu8c8brh"/><path class="itqqs6bpd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-sync-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.itqqs6bpd {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v2m0 10a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

.lqu8c8brh {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v2c-.175 0-.35 0-.523.029l-3.269.401a7.7 7.7 0 0 0-3.457 1.256l-.104.071l-.01.007a7.5 7.5 0 0 0-1.906 1.92l-.012.018l-.033.049A4 4 0 0 0 11 16v4H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

</style>
