<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ph0x6hbpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sunglasses-fill-round" /></template>
<style>
.ph0x6hbpt {
  fill: currentColor;
  d: path("M21 7a1 1 0 0 1 .992 1.124l-.69 5.519A3.827 3.827 0 0 1 17.5 17a4.2 4.2 0 0 1-4.076-3.183L12.719 11h-1.438l-.705 2.817A4.2 4.2 0 0 1 6.5 17c-.934 0-1.837-.34-2.536-.959a3.82 3.82 0 0 1-1.266-2.398l-.69-5.519A.997.997 0 0 1 3 7Z");
}

</style>
