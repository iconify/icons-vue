<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pij-h4b0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:import-fill-round" /></template>
<style>
.pij-h4b0j {
  fill: currentColor;
  d: path("M13 3v9.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0l-3-3a.999.999 0 1 1 1.414-1.414L11 12.586V3a1 1 0 0 1 2 0M9 6v3a2.999 2.999 0 0 0-2.121 5.121l3 3a3 3 0 0 0 4.242 0l3-3A3 3 0 0 0 15 9V6h4a3 3 0 0 1 3 3v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5V9a3 3 0 0 1 3-3Z");
}

</style>
