<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qcw_ihbrh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:exit-fill-round" /></template>
<style>
.qcw_ihbrh {
  fill: currentColor;
  d: path("M2 7a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v1.758l-1.879-1.879A3 3 0 0 0 15 9h-4a3 3 0 1 0 0 6h4a3 3 0 0 0 5.121 2.121L22 15.242V17a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5Zm15.293 7.293L18.586 13H11a1 1 0 0 1 0-2h7.586l-1.293-1.293a1 1 0 0 1 1.414-1.414l3 3a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414");
}

</style>
