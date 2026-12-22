<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o5p1u_mdz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:circle-reload-fill-round" /></template>
<style>
.o5p1u_mdz {
  fill: currentColor;
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m9-1a1.002 1.002 0 0 0 .801-1.598a2.59 2.59 0 0 1 2.367 1.153a1 1 0 0 0 1.664-1.11A4.61 4.61 0 0 0 9.99 7.856A1 1 0 0 0 8 8v2a1 1 0 0 0 1 1Zm3.01 5.144A1 1 0 0 0 16 16v-2a1 1 0 0 0-.991-1H13a1.002 1.002 0 0 0-.801 1.598a2.59 2.59 0 0 1-2.367-1.153a1 1 0 0 0-1.664 1.11a4.61 4.61 0 0 0 5.842 1.589");
}

</style>
