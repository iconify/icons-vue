<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iyzttldmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-plus-corner-fill-sharp" /></template>
<style>
.iyzttldmn {
  fill: currentColor;
  d: path("m12.057 17.387l-1.094 3.884a1 1 0 0 1-1.518.561a20 20 0 0 1-2.482-1.956C4.192 17.322 2.001 13.878 2 10a7.9 7.9 0 0 1 .629-3.114a8.02 8.02 0 0 1 4.257-4.257a8.004 8.004 0 0 1 10.485 4.257c.596 1.411.736 2.87.553 4.375a1 1 0 0 1-.726.843a3 3 0 0 0-2.126 2.219a1 1 0 0 1-.749.749a3.01 3.01 0 0 0-2.254 2.265zM7.236 7.832a3 3 0 1 0 5.527 2.335a3 3 0 0 0-5.527-2.335M19 15v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
