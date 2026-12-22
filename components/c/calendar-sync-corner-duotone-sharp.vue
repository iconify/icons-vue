<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ade9ojetq"/><path class="uxytd2bxy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-sync-corner-duotone-sharp" /></template>
<style>
.ade9ojetq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M20 9h-1l-3.596 1.846a7.7 7.7 0 0 0-1.653.84l-.104.071l-.01.007a7.5 7.5 0 0 0-1.906 1.92l-.012.018l-.033.049A4 4 0 0 0 11 16v5H4V5h16Z");
}

.ft5dv1b6b {
  fill: none;
}

.uxytd2bxy {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 21H4V5h16v4M4 9h16M8 3v2m8-2v2m5 15a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

</style>
