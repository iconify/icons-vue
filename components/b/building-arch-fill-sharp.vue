<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p8abv8n0p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:building-arch-fill-sharp" /></template>
<style>
.p8abv8n0p {
  fill: currentColor;
  d: path("M3 22a1 1 0 0 1 0-2V5a1 1 0 0 1 1-1h16a1 1 0 0 1 1 1v15a1 1 0 0 1 0 2h-6v-7a3 3 0 1 0-6 0v7Z");
}

</style>
