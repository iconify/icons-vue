<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dweh_0ief"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:taxi" /></template>
<style>
.dweh_0ief {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 5h4M8 15h.01M16 15h.01M12 18H6a2 2 0 0 1-2-2v-3.528a2 2 0 0 1 .211-.894l1.236-2.472A2 2 0 0 1 7.237 8h9.527a2 2 0 0 1 1.789 1.106l1.236 2.472a2 2 0 0 1 .211.894V16a2 2 0 0 1-2 2zm-6 0h2v2H6Zm10 0h2v2h-2ZM3 12h18");
}

</style>
