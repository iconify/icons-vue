<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2stinwoh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:dot-fill-round" /></template>
<style>
.z2stinwoh {
  fill: currentColor;
  d: path("M10 12a2 2 0 1 1 3.999-.001A2 2 0 0 1 10 12");
}

</style>
