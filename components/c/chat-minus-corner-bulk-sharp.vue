<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d21ehqbrw"/><path class="fjg0rxbet"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-minus-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d21ehqbrw {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M22 3v10a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3a1 1 0 0 1-1 1H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1");
}

.fjg0rxbet {
  d: path("M15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
