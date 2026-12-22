<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o2c7wm_cl"/><path class="oxlegdb9v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.o2c7wm_cl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M22 7.263v9.474a4 4 0 0 1-2.901 3.846l-4.555 1.302a3 3 0 0 1-.824.115h-3.44q-.42 0-.824-.115l-4.555-1.302A4 4 0 0 1 2 16.737V7.263a4 4 0 0 1 2.901-3.846l4.555-1.302Q9.86 2 10.28 2h3.44q.42 0 .824.115l4.555 1.302A4 4 0 0 1 22 7.263");
}

.oxlegdb9v {
  d: path("M13 21a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0ZM6.01 6a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2Z");
}

</style>
