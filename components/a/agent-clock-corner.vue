<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="forpm_paj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-clock-corner" /></template>
<style>
.forpm_paj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.25 21H5a2 2 0 0 1-2-2v-6a2 2 0 0 1 2-2h8m-4 0V9m-3 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m5 15a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

</style>
