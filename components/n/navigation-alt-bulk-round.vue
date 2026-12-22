<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ht0u73blv"/><path class="gv-i7sbzz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-alt-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gv-i7sbzz {
  d: path("M17.888 17.502a2.387 2.387 0 0 1-3.335 2.892l-1.211-.605a3 3 0 0 0-2.684 0l-1.211.605a2.387 2.387 0 0 1-3.335-2.892L9.786 6.479a2.335 2.335 0 0 1 4.428-.001ZM12.316 7.111A.316.316 0 0 0 12 6.883a.316.316 0 0 0-.316.228L8.009 18.134a.388.388 0 0 0 .544.472L9.764 18a5 5 0 0 1 4.472 0l1.211.606a.388.388 0 0 0 .544-.472Z");
}

.ht0u73blv {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m15.949 11.684l1.939 5.818a2.387 2.387 0 0 1-3.335 2.892l-1.211-.605a3 3 0 0 0-2.684 0l-1.211.605a2.387 2.387 0 0 1-3.335-2.892L9.786 6.479a2.335 2.335 0 0 1 4.428-.001Z");
}

</style>
