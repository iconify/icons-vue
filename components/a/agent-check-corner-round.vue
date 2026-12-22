<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iql-5pbrm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-check-corner-round" /></template>
<style>
.iql-5pbrm {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.681 20.942A4 4 0 0 1 11 21H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h4a4 4 0 0 1 3.823 2.82M9 11V9m-2 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m6 15l2 2l4-4");
}

</style>
