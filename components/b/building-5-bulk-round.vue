<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uuittcc3u"/><path class="kfg7n_g5s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-5-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kfg7n_g5s {
  d: path("M9 7h1a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2m5 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m-5 4h1a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2m5 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2m-5 4h1a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2m5 0h1a1 1 0 0 1 0 2h-1a1 1 0 0 1 0-2M3 22a1 1 0 0 1 0-2h18a1 1 0 0 1 0 2Z");
}

.uuittcc3u {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M19 22H5a1 1 0 0 1-1-1V7a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v14a1 1 0 0 1-1 1");
}

</style>
