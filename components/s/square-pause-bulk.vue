<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qebz58hxe"/><path class="dy9gnccmp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-pause-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.dy9gnccmp {
  d: path("M11 9v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0m4 0v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0");
}

.qebz58hxe {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

</style>
