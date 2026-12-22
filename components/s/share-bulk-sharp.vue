<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e909jr1pu"/><path class="lzeplr1og"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:share-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.e909jr1pu {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 10a1 1 0 0 1 1-1h16a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1Z");
}

.lzeplr1og {
  d: path("M13 5.414V13a1 1 0 0 1-2 0V5.414L9.707 6.707a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414ZM5 11v9h14v-9h-2a1 1 0 0 1 0-2h3a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V10a1 1 0 0 1 1-1h3a1 1 0 0 1 0 2Z");
}

</style>
