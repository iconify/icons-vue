<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cmv3cbkmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-measure-fill-round" /></template>
<style>
.cmv3cbkmf {
  fill: currentColor;
  d: path("M4 4v1h16V4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V7H4v1a1 1 0 0 1-2 0V4a1 1 0 0 1 2 0m3 7h2v3a1 1 0 0 0 2 0v-3h2v3a1 1 0 0 0 2 0v-3h2v4a1 1 0 0 0 2 0v-3.874A4.01 4.01 0 0 1 22 15v2a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4v-2a4.006 4.006 0 0 1 3-3.874V15a1 1 0 0 0 2 0Z");
}

</style>
