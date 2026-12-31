<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xnd_kbcfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock" /></template>
<style>
.xnd_kbcfs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 7v1.172a2 2 0 0 0 .586 1.414L17 13c4 4-2 10-6 6l-5.414-5.414A2 2 0 0 1 5 12.172V7m0 0V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2Z");
}

</style>
