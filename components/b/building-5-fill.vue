<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="msrv-acoa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-5-fill" /></template>
<style>
.msrv-acoa {
  fill: currentColor;
  d: path("M21 22H3a1 1 0 0 1 0-2h1V5a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v15h1a1 1 0 0 1 0 2M10 7H9a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m5 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2");
}

</style>
