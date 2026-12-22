<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ar-327btn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:synagogue-round" /></template>
<style>
.ar-327btn {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 21H8a4 4 0 0 1-4-4v-6.528a4 4 0 0 1 2.211-3.578l4-2a4 4 0 0 1 3.578 0l4 2A4 4 0 0 1 20 10.472V17a4 4 0 0 1-4 4zm0-12l3.464 6H8.536Zm0 8l3.464-6H8.536Z");
}

</style>
