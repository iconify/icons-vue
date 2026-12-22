<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vj7va5brl"/><path class="leqthpl0i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-zap-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.leqthpl0i {
  d: path("M18.414 17H20a1.002 1.002 0 0 1 .707 1.707l-3 3a.999.999 0 1 1-1.414-1.414L17.586 19H16a1.002 1.002 0 0 1-.707-1.707l3-3a.999.999 0 1 1 1.414 1.414Z");
}

.vj7va5brl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12.779 22H8a5 5 0 0 1-5-5v-5.185c0-1.442.622-2.813 1.708-3.763l3.999-3.5a5 5 0 0 1 6.586.001l4 3.499a5 5 0 0 1 1.628 2.877a.998.998 0 0 1-1.218 1.149a2.96 2.96 0 0 0-1.518.03a2.95 2.95 0 0 0-1.31.767l-3 3A3.01 3.01 0 0 0 13.166 19l.562 1.684A1.002 1.002 0 0 1 12.779 22");
}

</style>
