<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ediow5bxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-sync-corner-fill" /></template>
<style>
.ediow5bxv {
  fill: currentColor;
  d: path("M2 18V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v4a1 1 0 0 1-2 0V9H4v9a1 1 0 0 0 1 1h6a1 1 0 0 1 0 2H5a3 3 0 0 1-3-3m18.01-4.144A1 1 0 0 1 22 14v2a.997.997 0 0 1-1 1h-2a1.002 1.002 0 0 1-.801-1.598a2.59 2.59 0 0 0-2.367 1.153a1 1 0 0 1-1.664-1.11a4.61 4.61 0 0 1 5.842-1.589m-4.02 8.288A1 1 0 0 1 14 22v-2a1 1 0 0 1 .991-1H17a1.002 1.002 0 0 1 .801 1.598a2.59 2.59 0 0 0 2.367-1.153a1 1 0 0 1 1.664 1.11a4.61 4.61 0 0 1-5.842 1.589");
}

</style>
