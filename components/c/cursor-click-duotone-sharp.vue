<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="q3gzrwbmd"/><path class="m_4dyttbb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-click-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.m_4dyttbb {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m11 11l9 3l-4 2l-2 4zm-5 0H3m8-5V3M7 7L5 5m10 2l2-2M7 15l-2 2");
}

.q3gzrwbmd {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m11 11l9 3l-4 2l-2 4Z");
}

</style>
