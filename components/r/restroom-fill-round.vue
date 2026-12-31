<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwajqz85h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:restroom-fill-round" /></template>
<style>
.fwajqz85h {
  fill: currentColor;
  d: path("M4.236 3.832A3 3 0 1 1 9.763 6.17a3 3 0 0 1-5.527-2.338m10 0a3 3 0 1 1 5.527 2.338a3 3 0 0 1-5.527-2.338M10 14v6a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-6a2 2 0 0 1-2-2v-.5A2.5 2.5 0 0 1 4.5 9h5a2.5 2.5 0 0 1 2.5 2.5v.5a2 2 0 0 1-2 2m10 5v1a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-1a1.694 1.694 0 0 1-1.585-2.287l2.405-6.415A2 2 0 0 1 16.693 9h.614a2 2 0 0 1 1.873 1.298l2.405 6.415A1.692 1.692 0 0 1 20 19");
}

</style>
