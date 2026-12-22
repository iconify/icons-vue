<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l3h0twbhh"/><path class="xnhb6sbng"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-search-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.l3h0twbhh {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 8a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 21H7a5 5 0 0 1-5-5Z");
}

.xnhb6sbng {
  d: path("M3 7h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m11.579 9.165l1.128 1.128a.999.999 0 1 1-1.414 1.414l-1.128-1.128a3.5 3.5 0 1 1 1.414-1.414M10 14.5a1.5 1.5 0 1 0 3.001-.001A1.5 1.5 0 0 0 10 14.5");
}

</style>
