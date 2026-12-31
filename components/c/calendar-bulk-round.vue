<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rovwibb1o"/><path class="js2ftv88t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.js2ftv88t {
  d: path("M9 3v2a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0m8 0v2a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0M4 8h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2");
}

.rovwibb1o {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 9a5 5 0 0 1 5-5h8a5 5 0 0 1 5 5v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 22H8a5 5 0 0 1-5-5Z");
}

</style>
