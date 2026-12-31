<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c9io6ulao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-minus-fill-sharp" /></template>
<style>
.c9io6ulao {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0ZM3 21V10h18v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1m6-6a1 1 0 0 0 0 2h6a1 1 0 0 0 0-2Z");
}

</style>
