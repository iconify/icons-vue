<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vwc-nob5y"/><path class="ufzothbci"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-combo-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ufzothbci {
  d: path("M4 4v12c0 1.27.804 2.405 2 2.83V16a1 1 0 0 1 2 0v3h4v-5a1 1 0 0 1 2 0v5h4v-7a1 1 0 0 1 2 0v7h1a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5V4a1 1 0 0 1 2 0");
}

.vwc-nob5y {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5.974 6.612a5 5 0 0 1 6.309-.625l.543.362a3 3 0 0 0 3.786-.375l3.681-3.681a.999.999 0 1 1 1.414 1.414l-3.681 3.681a5 5 0 0 1-6.309.625l-.543-.362a3 3 0 0 0-3.786.375l-3.681 3.681a.999.999 0 1 1-1.414-1.414Z");
}

</style>
