<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mckrfxbdz"/><path class="l_ybogehq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pants-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.l_ybogehq {
  d: path("M6 6h12a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2");
}

.mckrfxbdz {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 2h12a1 1 0 0 1 1 1v3.929l1.99 13.93A1 1 0 0 1 20 22h-6a1 1 0 0 1-.976-.783L12 16.61l-1.024 4.607A1 1 0 0 1 10 22H4a.998.998 0 0 1-.99-1.141L5 6.929V3a1 1 0 0 1 1-1");
}

</style>
