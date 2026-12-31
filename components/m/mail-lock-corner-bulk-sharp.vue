<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="agjeb7bfr"/><path class="jgrwu1btw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-lock-corner-bulk-sharp" /></template>
<style>
.agjeb7bfr {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18.227 11h-.454a5.01 5.01 0 0 0-4.497 3.344c-.056.16-.152.302-.278.415A3 3 0 0 0 12 17v2a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v5.797a1 1 0 0 1-1.499.867A4.95 4.95 0 0 0 18.227 11");
}

.cuyn6tgcc {
  fill: currentColor;
}

.jgrwu1btw {
  d: path("M3.707 4.293L9.414 10h5.172l1.824-1.824l.001-.001l3.882-3.882a.999.999 0 1 1 1.414 1.414l-6 6A1 1 0 0 1 15 12H9a1 1 0 0 1-.707-.293l-6-6a.999.999 0 1 1 1.414-1.414M21 16a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0m-2 0a1 1 0 0 0-2 0Z");
}

</style>
