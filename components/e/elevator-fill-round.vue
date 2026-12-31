<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x9_vn3asw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:elevator-fill-round" /></template>
<style>
.x9_vn3asw {
  fill: currentColor;
  d: path("M7 2v20a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5m2 0a5 5 0 0 1 5 5v10a5 5 0 0 1-5 5Zm7.293 7.293l2-2a1 1 0 0 1 1.414 0l2 2a.999.999 0 1 1-1.414 1.414L19 9.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414m1.414 4L19 14.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-2 2a1 1 0 0 1-1.414 0l-2-2a.999.999 0 1 1 1.414-1.414");
}

</style>
