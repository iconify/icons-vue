<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tckc00nel"/><path class="uou-p6nin"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-close-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.tckc00nel {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 11a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v6a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22H9a5 5 0 0 1-5-5Z");
}

.uou-p6nin {
  d: path("M8.464 3.464A5.002 5.002 0 0 1 17 7a1 1 0 0 1-2 0a3 3 0 1 0-6 0a1 1 0 0 1-2 0a5 5 0 0 1 1.464-3.536m2.243 7.829L12 12.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L13.414 14l1.293 1.293a.999.999 0 1 1-1.414 1.414L12 15.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L10.586 14l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
