<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dz8djlbuy"/><path class="hy37l8b7w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mountain-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.dz8djlbuy {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m6.106 10.553l3-6a.998.998 0 0 1 1.788 0L13 8.764l1.106-2.211a.998.998 0 0 1 1.788 0l6 12A1 1 0 0 1 21 20H3a1 1 0 0 1-.894-1.447Z");
}

.hy37l8b7w {
  d: path("M9.106 4.553a.998.998 0 0 1 1.788 0L13 8.764l1.106-2.211a.998.998 0 0 1 1.788 0l6 12A1 1 0 0 1 21 20H3a1 1 0 0 1-.894-1.447ZM4.618 18h14.764L15 9.236l-1.106 2.211a.998.998 0 0 1-1.788 0L10 7.236Z");
}

</style>
