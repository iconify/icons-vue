<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m29qabboo"/><path class="llpvf5bty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bluetooth-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.llpvf5bty {
  d: path("m13.707 4.293l2 2a2.414 2.414 0 0 1 0 3.414a.999.999 0 1 1-1.414-1.414a.414.414 0 0 0 0-.586l-1.357-1.356A.999.999 0 0 1 11 6c0-.898.572-1.928 1.521-2.089a1.34 1.34 0 0 1 1.186.382m-2.414 7A1 1 0 0 1 13 12v5.586l2.293-2.293a.999.999 0 1 1 1.414 1.414l-3 3a1.36 1.36 0 0 1-1.186.382C11.572 19.928 11 18.898 11 18v-3.586l-2.293 2.293a.999.999 0 1 1-1.414-1.414Z");
}

.m29qabboo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m2.707 1.293l20 20a.999.999 0 1 1-1.414 1.414l-20-20a.999.999 0 1 1 1.414-1.414");
}

</style>
