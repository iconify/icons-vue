<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gm9tl1bzj"/><path class="ah9h7xbxq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock-bulk" /></template>
<style>
.ah9h7xbxq {
  d: path("M5 6h8a1 1 0 0 1 0 2H5a1 1 0 0 1 0-2");
}

.cuyn6tgcc {
  fill: currentColor;
}

.gm9tl1bzj {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M14 5v3.172a1 1 0 0 0 .293.707l3.414 3.414a5.6 5.6 0 0 1 1.279 1.913c.758 1.939.167 4.055-1.279 5.501a5.6 5.6 0 0 1-1.567 1.11c-1.24.59-2.65.671-3.934.169a5.6 5.6 0 0 1-1.913-1.279l-5.414-5.414A3 3 0 0 1 4 12.172V5a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3");
}

</style>
