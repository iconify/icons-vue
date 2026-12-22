<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sqlilzz_f"/><path class="bw6uddcse"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-edit-corner-bulk-round" /></template>
<style>
.bw6uddcse {
  d: path("M21 7a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm-7.707 10.293L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1v-3c0-.265.105-.52.293-.707");
}

.cuyn6tgcc {
  fill: currentColor;
}

.sqlilzz_f {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 3h10a5 5 0 0 1 5 5v3.336a1.002 1.002 0 0 1-1.707.707l-.168-.168a3.006 3.006 0 0 0-4.25 0l-4 4A3 3 0 0 0 11 18v2a1 1 0 0 1-1 1H7a5 5 0 0 1-5-5V8a5 5 0 0 1 5-5");
}

</style>
