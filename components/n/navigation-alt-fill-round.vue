<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qh8-dh8on"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:navigation-alt-fill-round" /></template>
<style>
.qh8-dh8on {
  fill: currentColor;
  d: path("M17.888 17.502a2.387 2.387 0 0 1-3.335 2.892l-1.211-.605a3 3 0 0 0-2.684 0l-1.211.605a2.387 2.387 0 0 1-3.335-2.892L9.786 6.479a2.335 2.335 0 0 1 4.428-.001Z");
}

</style>
