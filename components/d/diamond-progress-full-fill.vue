<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyqettvht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-progress-full-fill" /></template>
<style>
.yyqettvht {
  fill: currentColor;
  d: path("M13.707 21.707a2.414 2.414 0 0 1-3.414 0l-8-8a2.414 2.414 0 0 1 0-3.414l8-8a2.414 2.414 0 0 1 3.414 0l8 8a2.414 2.414 0 0 1 0 3.414Zm6.586-9.414a.414.414 0 0 0 0-.586l-8-8a.414.414 0 0 0-.586 0l-8 8a.414.414 0 0 0 0 .586l8 8a.414.414 0 0 0 .586 0Zm-7.586-6l5 5a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-5-5a.997.997 0 0 1 0-1.414l5-5a.997.997 0 0 1 1.414 0");
}

</style>
