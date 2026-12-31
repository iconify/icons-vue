<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efq8erb1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:archive-fill" /></template>
<style>
.efq8erb1u {
  fill: currentColor;
  d: path("M5 3h14a3 3 0 0 1 0 6H5a3 3 0 0 1 0-6m15 8v7a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3v-7Zm-6 2h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
