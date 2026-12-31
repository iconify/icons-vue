<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fve3lzb5e"/><path class="f_uhb2jxw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-chat-duotone-round" /></template>
<style>
.f_uhb2jxw {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11a3 3 0 1 0 6 0a3 3 0 0 0-6 0M3 21c0-2.21 2.239-4 5-4s5 1.79 5 4m4-12h-1l-2 2V5a2 2 0 0 1 2-2h3a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2z");
}

.ft5dv1b6b {
  fill: none;
}

.fve3lzb5e {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 9h-3l-2 2V5a2 2 0 0 1 2-2h3a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2M5 11a3 3 0 1 1 6 0a3 3 0 0 1-6 0M3 21c0-2.209 2.239-4 5-4s5 1.791 5 4Z");
}

</style>
