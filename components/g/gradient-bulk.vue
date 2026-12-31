<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qebz58hxe"/><path class="uo9d6pq5g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:gradient-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.qebz58hxe {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

.uo9d6pq5g {
  d: path("M5.158 6.221a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558M17.01 6a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm-6.392 2.916a1.501 1.501 0 0 1 2.764 1.168a1.501 1.501 0 0 1-2.764-1.168m-5.46 2.305a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558M17.01 11a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm-6.392 2.916a1.501 1.501 0 0 1 2.764 1.168a1.501 1.501 0 0 1-2.764-1.168m-5.46 2.305a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558M17.01 16a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Z");
}

</style>
