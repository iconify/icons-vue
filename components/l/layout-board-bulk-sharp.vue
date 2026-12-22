<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m_ax_bbup"/><path class="q76rm517z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:layout-board-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.m_ax_bbup {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 3h16a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1");
}

.q76rm517z {
  d: path("M13 9v5h7a1 1 0 0 1 0 2h-7v4a1 1 0 0 1-2 0V10H4a1 1 0 0 1 0-2h7V4a1 1 0 0 1 2 0Z");
}

</style>
