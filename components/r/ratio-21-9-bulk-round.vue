<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nchg0thkb"/><path class="ripfc3neb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ratio-21-9-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.nchg0thkb {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 7h10a5 5 0 0 1 0 10H7A5 5 0 0 1 7 7");
}

.ripfc3neb {
  d: path("M7 7h10a5 5 0 0 1 0 10H7A5 5 0 0 1 7 7m0 8h10a3 3 0 1 0 0-6H7a3 3 0 1 0 0 6");
}

</style>
