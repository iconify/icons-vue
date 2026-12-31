<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="racegdblq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:battery-warning" /></template>
<style>
.racegdblq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 7H5a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2m8-10h1a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2h-1m6-7v4M11 7v6m0 4h.01");
}

</style>
