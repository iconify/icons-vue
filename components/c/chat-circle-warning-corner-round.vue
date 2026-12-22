<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wxeiz2_7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-circle-warning-corner-round" /></template>
<style>
.wxeiz2_7l {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13.859 20.749A8.95 8.95 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.926-4.569M18 15v3m0 3h.01");
}

</style>
