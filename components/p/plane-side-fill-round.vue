<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-w-9wb-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:plane-side-fill-round" /></template>
<style>
.c-w-9wb-y {
  fill: currentColor;
  d: path("M8.566 9H19a3 3 0 1 1 0 6h-3.586L11 19.414A2 2 0 0 1 9.586 20H9a1.678 1.678 0 0 1-1.557-2.3l1.08-2.7H5.802a2 2 0 0 1-1.952-1.566L2.241 6.193A1.8 1.8 0 0 1 4 4h.434c.702 0 1.353.369 1.715.971Z");
}

</style>
