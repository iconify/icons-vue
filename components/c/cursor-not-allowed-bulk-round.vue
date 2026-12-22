<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qabgywblm"/><path class="tykr8ozlv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-not-allowed-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.qabgywblm {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m3.316 2.051l12 4a1.001 1.001 0 0 1 .198 1.806l-4.785 2.872l-2.872 4.785a.998.998 0 0 1-1.806-.198l-4-12a1.001 1.001 0 0 1 1.265-1.265");
}

.tykr8ozlv {
  d: path("m19.554 13.167l.002.002a4.606 4.606 0 1 1-6.388 1.276l.002-.003a4.6 4.6 0 0 1 6.384-1.275m-4.721 5.281l2.67-4.005a2.605 2.605 0 0 0-2.67 4.005m4.334-2.896l-2.67 4.006a2.607 2.607 0 0 0 2.67-4.006");
}

</style>
