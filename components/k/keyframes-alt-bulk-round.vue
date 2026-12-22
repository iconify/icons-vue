<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jp3ixj4ad"/><path class="u9k308jji"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:keyframes-alt-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.jp3ixj4ad {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m8.707 9.293l1 1a2.414 2.414 0 0 1 0 3.414l-2 2a2.414 2.414 0 0 1-3.414 0l-2-2a2.414 2.414 0 0 1 0-3.414l2-2a2.414 2.414 0 0 1 3.414 0Z");
}

.u9k308jji {
  d: path("m12.707 7.293l3 3a2.414 2.414 0 0 1 0 3.414l-3 3a.999.999 0 1 1-1.414-1.414l3-3a.414.414 0 0 0 0-.586l-3-3a.999.999 0 1 1 1.414-1.414m6 0l3 3a2.414 2.414 0 0 1 0 3.414l-3 3a.999.999 0 1 1-1.414-1.414l3-3a.414.414 0 0 0 0-.586l-3-3a1 1 0 0 1 1.414-1.414");
}

</style>
