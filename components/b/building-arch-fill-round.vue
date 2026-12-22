<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du0rlrbwf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-fill-round" /></template>
<style>
.du0rlrbwf {
  fill: currentColor;
  d: path("M21 22h-6v-7a3 3 0 1 0-6 0v7H3a1 1 0 0 1 0-2V9a5 5 0 0 1 5-5h8a5 5 0 0 1 5 5v11a1 1 0 0 1 0 2");
}

</style>
