<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fhym2_j1v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:exit-fill" /></template>
<style>
.fhym2_j1v {
  fill: currentColor;
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v3.758l-1.879-1.879A3 3 0 0 0 15 9h-4a3 3 0 1 0 0 6h4a3 3 0 0 0 5.121 2.121L22 15.242V19a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Zm15.293 9.293L18.586 13H11a1 1 0 0 1 0-2h7.586l-1.293-1.293a1 1 0 0 1 1.414-1.414l3 3a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414");
}

</style>
