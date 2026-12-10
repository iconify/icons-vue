<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":20,"height":20};
const content = `<path class="z5x3racma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:window-rectangle-portrait-20-filled" /></template>
<style>
.z5x3racma {
  fill: currentColor;
  d: path("M14 2a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H8a3 3 0 0 1-2.826-2H8a3 3 0 0 0 3-3V8a3 3 0 0 0-3-3H5a3 3 0 0 1 3-3zm-4 11a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V9.5h9zM8 6a2 2 0 0 1 2 2v.5H1V8a2 2 0 0 1 2-2z");
}

</style>
