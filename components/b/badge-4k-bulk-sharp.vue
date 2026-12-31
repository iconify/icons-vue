<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bc11tac6h"/><path class="e5pzfxo_t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:badge-4k-bulk-sharp" /></template>
<style>
.bc11tac6h {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 5a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.e5pzfxo_t {
  d: path("M7 11h2V9a1 1 0 0 1 2 0v6a1 1 0 0 1-2 0v-2H6a1 1 0 0 1-1-1V9a1 1 0 0 1 2 0Zm8 4a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0v1.586l2.293-2.293a.999.999 0 1 1 1.414 1.414L16.414 12l2.293 2.293a.999.999 0 1 1-1.414 1.414L15 13.414Z");
}

</style>
