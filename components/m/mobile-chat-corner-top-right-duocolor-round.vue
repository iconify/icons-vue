<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wy_t5ch7y"/><path class="eif5ne7iz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-top-right-duocolor-round" /></template>
<style>
.eif5ne7iz {
  d: path("M9.11 3H7a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h2a4 4 0 0 0 4-4v-2.898");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.wy_t5ch7y {
  stroke-opacity: 0.4;
  d: path("M17 8c-.64 0-1.36.36-2 1l-1 1c-.369.369-1-.262-1-1V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v1a2 2 0 0 1-2 2z");
}

</style>
