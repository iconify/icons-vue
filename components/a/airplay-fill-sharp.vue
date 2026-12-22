<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pe7_b5b7o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:airplay-fill-sharp" /></template>
<style>
.pe7_b5b7o {
  fill: currentColor;
  d: path("M3 16a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1h-3a1 1 0 0 1-.707-.293L12 10.414l-5.293 5.293A1 1 0 0 1 6 16Zm14 5H7a1.002 1.002 0 0 1-.707-1.707l5-5a1 1 0 0 1 1.414 0l5 5A1 1 0 0 1 17 21");
}

</style>
