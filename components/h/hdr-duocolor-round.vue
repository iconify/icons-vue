<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6dp13ftl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hdr-duocolor-round" /></template>
<style>
.v6dp13ftl {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 8v8m4-8v8m-4-4h4m3-4v8m0-8h1a3 3 0 0 1 3 3v2a3 3 0 0 1-3 3h-1m7-8v8m0-8h2a2 2 0 1 1 0 4h-2m2 0l2 4");
}

</style>
