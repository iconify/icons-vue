<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m-p98ub6e"/><path class="xomguackz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-warning-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.m-p98ub6e {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m3.106 7.553l1-2C4.847 4.072 6.31 3.001 8 3h8c1.69.001 3.153 1.072 3.894 2.552l1 2.001c.07.139.106.292.106.447v3.529a1.002 1.002 0 0 1-1.5.866A3 3 0 0 0 18 12c-.797 0-1.562.317-2.124.882A2.98 2.98 0 0 0 15 15v5a1 1 0 0 1-1 1H8a5 5 0 0 1-5-5V8c0-.155.036-.308.106-.447");
}

.xomguackz {
  d: path("M4 7h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2m15 11a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm-.99 2a1 1 0 0 1 0 2H18a1 1 0 0 1 0-2Z");
}

</style>
