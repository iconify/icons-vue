<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pou3e-bpx"/><path class="sri9cc-rc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-small-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.pou3e-bpx {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 9a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2Z");
}

.sri9cc-rc {
  d: path("M9 7h6a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2m0 8h6V9H9Z");
}

</style>
