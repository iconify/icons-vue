<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bhptdmkbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-minus-corner-fill-round" /></template>
<style>
.bhptdmkbh {
  fill: currentColor;
  d: path("M4 7a5 5 0 1 1 10.001.001A5 5 0 0 1 4 7m10 13.471V21a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1a6.9 6.9 0 0 1 .826-3.298A6.9 6.9 0 0 1 5.11 15.18a6.9 6.9 0 0 1 3.208-1.146a6.9 6.9 0 0 1 3.369.5a1 1 0 0 1 .541 1.307l-.001.002a3.004 3.004 0 0 0 1.273 3.762a1 1 0 0 1 .5.866M15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
