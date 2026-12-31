<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nfrszbctn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-hand-fill-round" /></template>
<style>
.nfrszbctn {
  fill: currentColor;
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m12-1V7a1 1 0 0 0-2 0v4h-1V8a1 1 0 0 0-2 0v6.586l-1.293-1.293a.999.999 0 1 0-1.414 1.414l3 3A1 1 0 0 0 10 18h3a4 4 0 0 0 4-4V9a1 1 0 0 0-2 0v2Z");
}

</style>
