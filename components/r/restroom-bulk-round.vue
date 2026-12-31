<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e74wwhdej"/><path class="v_eoxhbcc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:restroom-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.e74wwhdej {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m10 0a3 3 0 1 1 6 0a3 3 0 0 1-6 0M2 12v-.5A2.5 2.5 0 0 1 4.5 9h5a2.5 2.5 0 0 1 2.5 2.5v.5a2 2 0 0 1-2 2v6a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-6a2 2 0 0 1-2-2m10.415 4.713l2.405-6.415A2 2 0 0 1 16.693 9h.614a2 2 0 0 1 1.873 1.298l2.405 6.415A1.692 1.692 0 0 1 20 19v1a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-1a1.694 1.694 0 0 1-1.585-2.287");
}

.v_eoxhbcc {
  d: path("M4 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m10 0a3 3 0 1 1 6 0a3 3 0 0 1-6 0");
}

</style>
