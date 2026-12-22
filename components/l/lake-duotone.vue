<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qj14-flar"/><path class="nn7twgb4c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lake-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.nn7twgb4c {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 9H4c-.369 0-.369-.631 0-1l4-4a1.414 1.414 0 0 1 2 0l2 2a1.414 1.414 0 0 0 2 0l1-1a1.414 1.414 0 0 1 2 0l3 3c.369.369.369 1 0 1zm-8 6c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2M4 21c2 0 2-2 4-2s2 2 4 2s2-2 4-2s2 2 4 2");
}

.qj14-flar {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M4 9c-.369 0-.369-.631 0-1l4-4a1.415 1.415 0 0 1 2 0l2 2a1.415 1.415 0 0 0 2 0l1-1a1.415 1.415 0 0 1 2 0l3 3c.369.369.369 1 0 1Z");
}

</style>
