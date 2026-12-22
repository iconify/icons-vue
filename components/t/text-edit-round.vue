<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ima5_acrd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:text-edit-round" /></template>
<style>
.ima5_acrd {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 15v-3l8.293-8.293a1 1 0 0 1 1.414 0l1.586 1.586a1 1 0 0 1 0 1.414L12 15zm6-9l3 3M3 21l3-3l3 3m4 0h8");
}

</style>
