<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gq0n4n59r"/><path class="f9-zt-6ty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lock-edit-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f9-zt-6ty {
  d: path("M7 9V7a5 5 0 0 1 10 0v2a1 1 0 0 1-2 0V7a3 3 0 1 0-6 0v2a1 1 0 0 1-2 0m6 9c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1Z");
}

.gq0n4n59r {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m15.805 11.945l-3.93 3.93A3 3 0 0 0 11 18v3a1 1 0 0 1-1 1H8a5 5 0 0 1-5-5v-4a5 5 0 0 1 5-5h8a1 1 0 0 1 .928 1.374l-.902 2.238a1 1 0 0 1-.221.333");
}

</style>
