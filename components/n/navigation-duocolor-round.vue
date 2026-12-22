<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxavzfbmx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-duocolor-round" /></template>
<style>
.vxavzfbmx {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 6l5.205 1.735c1.4.467 1.538 2.394.217 3.054l-3.23 1.615a4 4 0 0 0-1.788 1.789l-1.615 3.23c-.66 1.32-2.587 1.183-3.054-.218l-3.47-10.41c-.521-1.564.966-3.051 2.53-2.53z");
}

</style>
