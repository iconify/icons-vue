<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="smnlrac2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-fill-round" /></template>
<style>
.smnlrac2x {
  fill: currentColor;
  d: path("M17.521 6.786a2.657 2.657 0 0 1 .349 4.897l-3.23 1.615a3 3 0 0 0-1.342 1.342l-1.615 3.23a2.657 2.657 0 0 1-4.897-.349l-3.47-10.41a3 3 0 0 1 3.795-3.795Z");
}

</style>
