<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0exxibva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-circle-minus-corner-fill-sharp" /></template>
<style>
.c0exxibva {
  fill: currentColor;
  d: path("M20.889 14H15a3 3 0 0 0-2.493 1.323a3.004 3.004 0 0 0 .993 4.282a1 1 0 0 1 .5.866v.417a1 1 0 0 1-.888.994c-.95.107-1.91.077-2.851-.091a10 10 0 0 1-2.392-.745l-4.673.935a1 1 0 0 1-1.177-1.177l.935-4.673a9.945 9.945 0 1 1 18.929-3.02a1 1 0 0 1-.994.889M15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
