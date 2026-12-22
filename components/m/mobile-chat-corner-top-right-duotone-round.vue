<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="exinj-k1g"/><path class="m-l3uxbsx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-top-right-duotone-round" /></template>
<style>
.exinj-k1g {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M9.084 3.966A6 6 0 0 0 9 5v4c.004 2.357 1.613 4.629 4 5.049V17a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h2.11ZM19 8h-2c-.773 0-1.472.473-2 1l-1 1c-.369.369-1-.262-1-1V5a2.003 2.003 0 0 1 2-2h4a2.003 2.003 0 0 1 2 2v1a2.003 2.003 0 0 1-2 2");
}

.ft5dv1b6b {
  fill: none;
}

.m-l3uxbsx {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.11 3H7a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h2a4 4 0 0 0 4-4v-2.898M17 8c-.64 0-1.36.36-2 1l-1 1c-.369.369-1-.262-1-1V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v1a2 2 0 0 1-2 2z");
}

</style>
