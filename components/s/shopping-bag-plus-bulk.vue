<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nghw7-bhg"/><path class="qkkmb3boj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-plus-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.nghw7-bhg {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 9a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3Z");
}

.qkkmb3boj {
  d: path("M8.464 3.464A5.002 5.002 0 0 1 17 7a1 1 0 0 1-2 0a3 3 0 1 0-6 0a1 1 0 0 1-2 0a5 5 0 0 1 1.464-3.536M13 11v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2H9a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
