<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sqaqy9urb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:elevator-fill" /></template>
<style>
.sqaqy9urb {
  fill: currentColor;
  d: path("M7 2v20H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3Zm2 20V2h2a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3Zm7.293-12.707l2-2a1 1 0 0 1 1.414 0l2 2a.999.999 0 1 1-1.414 1.414L19 9.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414m1.414 4L19 14.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-2 2a1 1 0 0 1-1.414 0l-2-2a.999.999 0 1 1 1.414-1.414");
}

</style>
