<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p2-17_aea"/><path class="npu62unhw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:candy-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.npu62unhw {
  d: path("M15.019 2.804a1.001 1.001 0 0 1 1.688-.511l5 5a1 1 0 0 1-.511 1.688l-5 1a1 1 0 0 1-.903-.274l-1-1a1 1 0 0 1-.274-.903Zm1.067 4.867l.243.243l2.643-.528l-2.358-2.358ZM8.981 21.196a1.001 1.001 0 0 1-1.688.511l-5-5a1 1 0 0 1 .511-1.688l5-1a1 1 0 0 1 .903.274l1 1a1 1 0 0 1 .274.903Zm-1.067-4.867l-.243-.243l-2.643.528l2.358 2.358Z");
}

.p2-17_aea {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m14.29 6.453l.729-3.649a1.001 1.001 0 0 1 1.688-.511l5 5a1 1 0 0 1-.511 1.688l-3.649.729a6 6 0 0 1-7.837 7.837l-.729 3.649a1.001 1.001 0 0 1-1.688.511l-5-5a1 1 0 0 1 .511-1.688l3.649-.729a6 6 0 0 1 7.837-7.837");
}

</style>
