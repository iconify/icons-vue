<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jr806ul6e"/><path class="yr5j4obuo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-alt-1-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.jr806ul6e {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M13 17a1 1 0 0 0-2 0v1a4 4 0 0 1-8 0v-6.185a5 5 0 0 1 1.707-3.763l4-3.5a5 5 0 0 1 6.586 0l4 3.5A5 5 0 0 1 21 11.815V18a4 4 0 0 1-8 0Z");
}

.yr5j4obuo {
  d: path("M11 17v1a4 4 0 0 1-8 0v-6.185a5 5 0 0 1 1.707-3.763l4-3.5a5 5 0 0 1 6.586 0l4 3.5A5 5 0 0 1 21 11.815V18a4 4 0 0 1-8 0v-1a1 1 0 0 0-2 0m4 1a2 2 0 1 0 4 0v-6.185a3 3 0 0 0-1.024-2.258l-4-3.5a3 3 0 0 0-3.952 0l-4 3.5A3 3 0 0 0 5 11.815V18a2 2 0 1 0 4 0v-1a3 3 0 1 1 6 0Z");
}

</style>
