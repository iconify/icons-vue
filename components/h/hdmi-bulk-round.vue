<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="q6cexacpu"/><path class="f-8ytsblx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hdmi-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f-8ytsblx {
  d: path("M8 10h8a1 1 0 0 1 0 2H8a1 1 0 0 1 0-2");
}

.q6cexacpu {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M19 6a3 3 0 0 1 3 3v1.394a2.94 2.94 0 0 1-.504 1.665l-3.07 4.605A3 3 0 0 1 15.93 18H8.07a3 3 0 0 1-2.496-1.336l-3.07-4.605A2.94 2.94 0 0 1 2 10.394V9a3 3 0 0 1 3-3Z");
}

</style>
