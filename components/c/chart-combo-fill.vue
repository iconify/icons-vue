<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xrsldffmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-combo-fill" /></template>
<style>
.xrsldffmz {
  fill: currentColor;
  d: path("M2 4a1 1 0 0 1 2 0v4.586l3.134-3.134a3 3 0 0 1 3.785-.375l3.271 2.181a1 1 0 0 0 1.262-.124l4.841-4.841a.999.999 0 1 1 1.414 1.414l-4.841 4.841a3 3 0 0 1-3.785.375L9.81 6.742a1 1 0 0 0-1.262.124L4 11.414V18a1 1 0 0 0 1 1h1v-3a1 1 0 0 1 2 0v3h4v-5a1 1 0 0 1 2 0v5h4v-7a1 1 0 0 1 2 0v7h1a1 1 0 0 1 0 2H5a3 3 0 0 1-3-3Z");
}

</style>
