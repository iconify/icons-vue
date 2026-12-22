<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oqkf8emty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-sharp" /></template>
<style>
.oqkf8emty {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.355 21H3V3h18v10M3 16l5-5l3.675 3.675M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m3 9h6");
}

</style>
