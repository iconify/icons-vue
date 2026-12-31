<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wazksgb_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:soap-dispenser-fill-round" /></template>
<style>
.wazksgb_q {
  fill: currentColor;
  d: path("M13 2a3 3 0 0 1 3 3a1 1 0 0 1-2 0a.997.997 0 0 0-1-1v2a2 2 0 0 1 2 2v.126A4.01 4.01 0 0 1 18 12v6a4 4 0 0 1-4 4h-4a4 4 0 0 1-4-4v-6a4.006 4.006 0 0 1 3-3.874V8a2 2 0 0 1 2-2V4H9a1 1 0 0 1 0-2Z");
}

</style>
