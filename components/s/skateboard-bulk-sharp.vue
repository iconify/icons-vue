<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ca2dxlk9a"/><path class="hkdh6lnph"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skateboard-bulk-sharp" /></template>
<style>
.ca2dxlk9a {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5.236 12.832a3 3 0 1 1 5.527 2.338a3 3 0 0 1-5.527-2.338m8 0a3 3 0 1 1 5.527 2.338a3 3 0 0 1-5.527-2.338m-5.943 1.875a.999.999 0 1 0 1.414-1.414a.999.999 0 1 0-1.414 1.414m8 0a.999.999 0 1 0 1.414-1.414a.999.999 0 1 0-1.414 1.414");
}

.cuyn6tgcc {
  fill: currentColor;
}

.hkdh6lnph {
  d: path("M6.303 10h11.394l2.748-1.832a1 1 0 0 1 1.11 1.664l-3 2A1 1 0 0 1 18 12H6a1 1 0 0 1-.555-.168l-3-2a1 1 0 0 1 1.11-1.664Z");
}

</style>
