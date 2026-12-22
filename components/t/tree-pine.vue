<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ev956pb3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tree-pine" /></template>
<style>
.ev956pb3b {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 7l4.293 4.293c.26.26.076.707-.293.707h-3l5.293 5.293c.26.26.076.707-.293.707H4a.414.414 0 0 1-.293-.707L9 12H6a.414.414 0 0 1-.293-.707L10 7H8a.35.35 0 0 1-.22-.625L11.376 3.5a1 1 0 0 1 1.25 0l3.594 2.875A.35.35 0 0 1 16 7zm-2 11v3");
}

</style>
