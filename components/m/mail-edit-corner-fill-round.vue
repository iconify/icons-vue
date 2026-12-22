<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jmua9lioj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-edit-corner-fill-round" /></template>
<style>
.jmua9lioj {
  fill: currentColor;
  d: path("M5.096 6.682L3.677 5.263A4.98 4.98 0 0 1 7 4h10c1.228 0 2.406.445 3.323 1.263l-4.03 4.03l-.001.001C15.733 9.85 14.752 10 14 10h-4c-.762 0-1.73-.146-2.293-.707Zm-2.627.201l3.824 3.824C7.256 11.668 8.678 12 10 12h4q.172 0 .344-.008h.007l.821-.82a3.99 3.99 0 0 1 3.223-1.152l3.136-3.137c.31.664.47 1.384.469 2.117v2.336a1.002 1.002 0 0 1-1.707.707l-.168-.168a3.006 3.006 0 0 0-4.25 0l-4 4A3 3 0 0 0 11 18v1a1 1 0 0 1-1 1H7a5 5 0 0 1-5-5V9c0-.733.158-1.453.469-2.117M13 21v-3c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1");
}

</style>
