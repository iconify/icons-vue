<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vncrzvb1u"/><path class="na-wsvbok"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-plus-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.na-wsvbok {
  d: path("M3 7h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m16 10h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0Z");
}

.vncrzvb1u {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 3h10a5 5 0 0 1 5 5v4.347a1 1 0 0 1-1.747.665a2.996 2.996 0 0 0-4.4-.114a2.95 2.95 0 0 0-.781 1.425a1 1 0 0 1-.749.749a2.96 2.96 0 0 0-1.244.618a3 3 0 0 0-.683 3.81a.998.998 0 0 1-.866 1.5H7a5 5 0 0 1-5-5V8a5 5 0 0 1 5-5");
}

</style>
