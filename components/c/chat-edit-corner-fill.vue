<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2xrp0blh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-edit-corner-fill" /></template>
<style>
.r2xrp0blh {
  fill: currentColor;
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v6.336a1.002 1.002 0 0 1-1.707.707l-.168-.168a3.006 3.006 0 0 0-4.25 0l-4 4a2.96 2.96 0 0 0-.785 1.375a1 1 0 0 1-.968.75H8c-.478 0-.973.388-1.294.708l-1.999 1.999a1.36 1.36 0 0 1-1.186.382C2.572 20.928 2 19.898 2 19Zm11 16v-3c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1");
}

</style>
