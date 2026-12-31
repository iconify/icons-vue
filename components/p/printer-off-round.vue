<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zwmhudkfl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:printer-off-round" /></template>
<style>
.zwmhudkfl {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 17a3 3 0 0 1-3-3v-3a4 4 0 0 1 4-4m6 0h4a4 4 0 0 1 4 4v3a3 3 0 0 1-.129.871M9.101 3.101q.435-.1.899-.101h4a4 4 0 0 1 4 4m0 11a3 3 0 0 1-3 3H9a3 3 0 0 1 0-6h6M2 2l20 20");
}

</style>
