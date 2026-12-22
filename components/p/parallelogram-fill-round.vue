<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qoqnk29lx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:parallelogram-fill-round" /></template>
<style>
.qoqnk29lx {
  fill: currentColor;
  d: path("M18.324 19.651A3 3 0 0 1 15.396 22H5a2.604 2.604 0 0 1-2.542-3.169L5.676 4.349A3 3 0 0 1 8.604 2H19a2.604 2.604 0 0 1 2.542 3.169Z");
}

</style>
