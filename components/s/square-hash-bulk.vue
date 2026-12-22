<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qebz58hxe"/><path class="m9t0-m_4h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-hash-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.m9t0-m_4h {
  d: path("M11.62 9h1.96l.439-2.196a1 1 0 0 1 1.962.392L15.62 9H16a1 1 0 0 1 0 2h-.78l-.4 2H16a1 1 0 0 1 0 2h-1.58l-.439 2.196a1 1 0 0 1-1.962-.392L12.38 15h-1.96l-.439 2.196a1 1 0 0 1-1.962-.392L8.38 15H8a1 1 0 0 1 0-2h.78l.4-2H8a1 1 0 0 1 0-2h1.58l.439-2.196a1.001 1.001 0 0 1 1.962.392Zm1.56 2h-1.96l-.4 2h1.96Z");
}

.qebz58hxe {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

</style>
