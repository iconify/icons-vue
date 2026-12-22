<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uu2v7k6ss"/><path class="jxwq6_-hp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-garage-open-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.jxwq6_-hp {
  d: path("M10 14a.997.997 0 0 0-1 1v4a3 3 0 1 1-6 0v-7.185a5 5 0 0 1 1.707-3.763l4-3.5a5 5 0 0 1 6.586 0l4 3.5A5 5 0 0 1 21 11.815V19a3 3 0 1 1-6 0v-4a.997.997 0 0 0-1-1Zm4-2a3 3 0 0 1 3 3v4a1 1 0 0 0 2 0v-7.185a3 3 0 0 0-1.024-2.258l-4-3.5a3 3 0 0 0-3.952 0l-4 3.5A3 3 0 0 0 5 11.815V19a1 1 0 0 0 2 0v-4a3 3 0 0 1 3-3Z");
}

.uu2v7k6ss {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M17 21.901V15a3 3 0 0 0-3-3h-4a3 3 0 0 0-3 3v6.901A5.01 5.01 0 0 1 3 17v-5.185a5 5 0 0 1 1.707-3.763l4-3.5a5 5 0 0 1 6.586 0l4 3.5A5 5 0 0 1 21 11.815V17a5.01 5.01 0 0 1-4 4.901");
}

</style>
