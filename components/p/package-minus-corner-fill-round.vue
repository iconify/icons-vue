<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mgbpfxkap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-minus-corner-fill-round" /></template>
<style>
.mgbpfxkap {
  fill: currentColor;
  d: path("M4.106 5.552C4.847 4.072 6.31 3.001 8 3h8c1.69.001 3.153 1.072 3.894 2.552l1 2.001c.07.139.106.292.106.447v5a1 1 0 0 1-2 0V9H5v7a3 3 0 0 0 3 3h3.535a1 1 0 0 1 0 2H8a5 5 0 0 1-5-5V8c0-.155.036-.308.106-.447ZM15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
