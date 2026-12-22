<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fttfejbrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-5-fill-sharp" /></template>
<style>
.fttfejbrw {
  fill: currentColor;
  d: path("M4 3a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v17h1a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2h1Zm6 4H9a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m5 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2");
}

</style>
