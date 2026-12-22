<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pvft5ssvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-fill" /></template>
<style>
.pvft5ssvd {
  fill: currentColor;
  d: path("M21 22h-6v-7a3 3 0 1 0-6 0v7H3a1 1 0 0 1 0-2V7a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v13a1 1 0 0 1 0 2");
}

</style>
