<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2ane1hfu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cheese-fill-round" /></template>
<style>
.l2ane1hfu {
  fill: currentColor;
  d: path("M21.93 9H2.764l11.789-5.894A1 1 0 0 1 15 3a7.006 7.006 0 0 1 6.93 6m-10.874 2c.626 5.328 6.262 5.328 6.888 0H22v7a3 3 0 0 1-3 3h-7a1 1 0 0 1-1-1a2 2 0 1 0-4 0a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3v-7Z");
}

</style>
