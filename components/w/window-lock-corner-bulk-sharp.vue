<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qqzyn0bee"/><path class="gex6c5b3j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-lock-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gex6c5b3j {
  d: path("M21 7a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm0 9a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0m-2 0a1 1 0 0 0-2 0Z");
}

.qqzyn0bee {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 3h18a1 1 0 0 1 1 1v6.797a1 1 0 0 1-1.5.866a5.012 5.012 0 0 0-7.224 2.681c-.056.16-.152.302-.278.415A3 3 0 0 0 12 17v3a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1");
}

</style>
