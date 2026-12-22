<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxh1451fb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-right-fill-round" /></template>
<style>
.vxh1451fb {
  fill: currentColor;
  d: path("M9 9a1.416 1.416 0 0 1 2.414-1L14 10.586a2 2 0 0 1 0 2.828L11.414 16A1.416 1.416 0 0 1 9 15Z");
}

</style>
