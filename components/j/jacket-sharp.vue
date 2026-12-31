<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kz5-pbbvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:jacket-sharp" /></template>
<style>
.kz5-pbbvd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 3L5 5L3 15l4 1v5h10v-5l4-1l-2-10l-3-2M7 13v3m10-3v3M8 3l4 6l4-6Zm4 6v12");
}

</style>
