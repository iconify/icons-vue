<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sal-cwmrv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock-round" /></template>
<style>
.sal-cwmrv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 7v.343a4 4 0 0 0 1.172 2.829L17 13c4 4-2 10-6 6l-4.828-4.828A4 4 0 0 1 5 11.343V7m0 0V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2Z");
}

</style>
