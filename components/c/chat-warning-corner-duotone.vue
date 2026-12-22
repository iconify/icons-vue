<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gn31g1q5p"/><path class="jn57vqxzf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-warning-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gn31g1q5p {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 3h14a2 2 0 0 1 2 2v6.535h-1A4 4 0 0 0 14 15v2H8c-.778 0-1.469.47-2 1l-2 2c-.369.369-1-.262-1-1V5a2 2 0 0 1 2-2");
}

.jn57vqxzf {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 17H8c-.64 0-1.36.36-2 1l-2 2c-.369.369-1-.262-1-1V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v6.535M18 15v3m0 3h.01");
}

</style>
