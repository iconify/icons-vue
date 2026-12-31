<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vi9ohkc_z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cherry-fill-sharp" /></template>
<style>
.vi9ohkc_z {
  fill: currentColor;
  d: path("M14.447 3.106a1 1 0 0 1 .553.88v.015c0 .766.138 1.527.374 2.255c.243.749.577 1.464.908 2.178c.206.444.411.889.601 1.34q.315.74.556 1.506c.286.922.464 1.875.531 2.838a4.001 4.001 0 1 1-2.005.017c-.103-1.269-.434-2.42-.925-3.585c-.544-1.291-1.223-2.529-1.63-3.874c-.588.712-1.233 1.373-1.877 2.033c-1.514 1.551-3.153 3.187-3.473 5.433a4 4 0 1 1-2.012-.028c.259-2.374 1.538-4.145 3.126-5.835a9 9 0 0 1-5.729-1.447a1 1 0 0 1-.313-1.328a6.4 6.4 0 0 1 2.345-2.366c2.613-1.536 6.306-1.363 8.969-.033Z");
}

</style>
