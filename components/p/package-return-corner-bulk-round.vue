<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vp0-f5b0s"/><path class="v8zverwuh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-return-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.v8zverwuh {
  d: path("M4 7h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2m18 9a3 3 0 0 1-3 3h-2.586l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414L16.414 17H19a1 1 0 0 0 1-1v-1a1 1 0 0 1 2 0Z");
}

.vp0-f5b0s {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m3.106 7.553l1-2C4.847 4.072 6.31 3.001 8 3h8c1.69.001 3.153 1.072 3.894 2.552l1 2.001c.07.139.106.292.106.447v3a1 1 0 0 1-1 1h-3a3 3 0 0 0-2.125.875l-3 3A3 3 0 0 0 11 17.988v.03a2.9 2.9 0 0 0 .396 1.483A1 1 0 0 1 10.529 21H8a5 5 0 0 1-5-5V8c0-.155.036-.308.106-.447");
}

</style>
