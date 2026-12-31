<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q3n9yml7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bulb-off-sharp" /></template>
<style>
.q3n9yml7p {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M15.218 14.218c-.137.274-.218.535-.218.782v3H9v-3c0-1.5-3-3.5-3-6c0-1.144.32-2.214.876-3.124m3.381-2.619A6 6 0 0 1 18 9c0 .563-.152 1.1-.388 1.612M9 21h6M3 2l19 19");
}

</style>
