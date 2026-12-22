<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nyngtknyw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:award-fill" /></template>
<style>
.nyngtknyw {
  fill: currentColor;
  d: path("m15.14 15.258l1.492 4.477a1.413 1.413 0 0 1-1.974 1.712L12 20.118l-2.658 1.329a1.415 1.415 0 0 1-1.974-1.712l1.492-4.477A7.003 7.003 0 0 1 12 2a7.002 7.002 0 0 1 3.14 13.258");
}

</style>
