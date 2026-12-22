<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e1a3v7bap"/><path class="qlkkm8byn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-check-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.e1a3v7bap {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 3h18a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1q-.222-.002-.441.028l-.007.001a3 3 0 0 0-1.677.846l-1.293 1.293a1 1 0 0 1-1.175.177a3.005 3.005 0 0 0-4.01 4.156A1 1 0 0 1 11.53 21H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1");
}

.qlkkm8byn {
  d: path("M3 7h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m14 11.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

</style>
