<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qx30qd-8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-edit-corner-fill-round" /></template>
<style>
.qx30qd-8o {
  fill: currentColor;
  d: path("M21.901 8H2.099A5.01 5.01 0 0 1 7 4h10a5.01 5.01 0 0 1 4.901 4m-.401 2a.5.5 0 0 1 0 1H18a3 3 0 0 0-2.125.875l-4 4A3 3 0 0 0 11 17.998V19a1 1 0 0 1-1 1H7a5 5 0 0 1-5-5v-5ZM13 21v-3c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1m-4-7H7a1 1 0 0 0 0 2h2a1 1 0 0 0 1-1v-.008A1 1 0 0 0 9 14");
}

</style>
