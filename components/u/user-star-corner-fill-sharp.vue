<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xu-qmbc_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-star-corner-fill-sharp" /></template>
<style>
.xu-qmbc_c {
  fill: currentColor;
  d: path("M4.393 5.054a5.001 5.001 0 1 1 9.213 3.893a5.001 5.001 0 0 1-9.213-3.893m8.531 14.52c.213.213.319.511.288.811q-.028.27-.009.54A1 1 0 0 1 12.206 22H3a1 1 0 0 1-1-1a6.9 6.9 0 0 1 .85-3.344a6.9 6.9 0 0 1 2.344-2.531a6.9 6.9 0 0 1 3.273-1.104a6.9 6.9 0 0 1 3.402.592a1.004 1.004 0 0 1 .475 1.381a3.005 3.005 0 0 0 .531 3.531Zm5.97-4.721l.666 1.331l1.581.226a1.001 1.001 0 0 1 .566 1.697l-1.136 1.136l.215 1.293a1 1 0 0 1-.392.968a1 1 0 0 1-1.041.09L18 20.918l-1.353.676a1 1 0 0 1-1.041-.09a1 1 0 0 1-.392-.968l.215-1.293l-1.136-1.136a1.001 1.001 0 0 1 .566-1.697l1.581-.226l.666-1.331a.998.998 0 0 1 1.788 0");
}

</style>
