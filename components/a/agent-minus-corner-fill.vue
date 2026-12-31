<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xsktaqb0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-minus-corner-fill" /></template>
<style>
.xsktaqb0t {
  fill: currentColor;
  d: path("M8 10v-.987l-.001-.002c-.028-.134-.107-.261-.177-.375a4.9 4.9 0 0 0-1.458-1.458c-.114-.07-.241-.149-.375-.177L5.986 7a1 1 0 0 1 0-2l.003-.001c.134-.028.261-.107.375-.177a4.9 4.9 0 0 0 1.458-1.458c.07-.114.149-.241.177-.375L8 2.986a1 1 0 0 1 2 0l.001.003c.028.134.107.261.177.375a4.9 4.9 0 0 0 1.458 1.458c.114.07.241.149.375.177l.003.001a1 1 0 0 1 0 2l-.003.001c-.134.028-.261.107-.375.177a4.9 4.9 0 0 0-1.458 1.458c-.07.114-.149.241-.177.375L10 9.013V10h3a2.997 2.997 0 0 1 3 3a1 1 0 0 1-1 1a3.003 3.003 0 0 0-1.5 5.605a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3v-6a3 3 0 0 1 3-3Zm-4 7a1 1 0 0 0 2 0v-2a1 1 0 0 0-2 0Zm6-2a1 1 0 0 0-2 0v2a1 1 0 0 0 2 0Zm5 1h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
