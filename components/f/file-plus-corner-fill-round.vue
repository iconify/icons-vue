<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i4zaquqof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-plus-corner-fill-round" /></template>
<style>
.i4zaquqof {
  fill: currentColor;
  d: path("m13.707 2.293l6 6A1 1 0 0 1 20 9v2.122a1 1 0 0 1-1.25.968a3.01 3.01 0 0 0-3.678 2.233a1 1 0 0 1-.749.749a2.95 2.95 0 0 0-1.425.781a2.997 2.997 0 0 0 .114 4.4A1.002 1.002 0 0 1 12.347 22H9a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5h4c.265 0 .52.105.707.293M13 4v2a2 2 0 0 0 2 2h2Zm6 11v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
