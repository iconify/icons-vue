<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wge0lxmdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-play-fill-sharp" /></template>
<style>
.wge0lxmdh {
  fill: currentColor;
  d: path("M10 3c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Zm5.979 9.122l-5.5-3A1 1 0 0 0 9 10v6a1 1 0 0 0 1.479.878l5.5-3a1 1 0 0 0 0-1.756");
}

</style>
