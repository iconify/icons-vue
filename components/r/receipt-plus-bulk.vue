<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zmxr37whs"/><path class="f29hb555d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:receipt-plus-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.f29hb555d {
  d: path("M13 8v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2H9a1 1 0 0 1 0-2h2V8a1 1 0 0 1 2 0");
}

.zmxr37whs {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 2h12a3 3 0 0 1 3 3v15a1.616 1.616 0 0 1-2.342 1.447L16 20.118l-3.106 1.553a2 2 0 0 1-1.788 0L8 20.118l-2.658 1.329A1.618 1.618 0 0 1 3 20V5a3 3 0 0 1 3-3");
}

</style>
