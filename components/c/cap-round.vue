<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qat2wna0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cap-round" /></template>
<style>
.qat2wna0t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M4 15v-1a8 8 0 1 1 16 0v1M12 4v2m-8 9a17 17 0 0 1 16 0c.61.33 1 1.01 1 1.73V18a2.006 2.006 0 0 1-3.06 1.7a11.23 11.23 0 0 0-11.88 0A2.006 2.006 0 0 1 3 18v-1.27c0-.72.39-1.4 1-1.73");
}

</style>
