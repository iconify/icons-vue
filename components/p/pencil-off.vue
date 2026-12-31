<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpttalbak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pencil-off" /></template>
<style>
.qpttalbak {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m4 16l5.5-5.5M13 7l2-2a1.414 1.414 0 0 1 2 0l2 2a1.414 1.414 0 0 1 0 2l-2 2m-3.5 3.5L8 20m0 0H4v-4M2 3l19 19");
}

</style>
