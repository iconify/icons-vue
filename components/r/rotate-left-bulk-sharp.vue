<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qr2aa-f9s"/><path class="jihoxxbnh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rotate-left-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.jihoxxbnh {
  d: path("M14.414 5H19a1 1 0 0 1 1 1v4a1 1 0 0 1-2 0V7h-3.586l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414Z");
}

.qr2aa-f9s {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 5h3a1 1 0 0 1 1 1a2.98 2.98 0 0 0 .879 2.12l3 3.001a2.99 2.99 0 0 0 2.997.748a1 1 0 0 1 1.001.25c.278.28.609.501.974.652c.364.152.755.23 1.149.229a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1");
}

</style>
