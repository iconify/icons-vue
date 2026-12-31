<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d5jpfo7ad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tie-fill-round" /></template>
<style>
.d5jpfo7ad {
  fill: currentColor;
  d: path("M15.618 6H8.382l-.829-1.658A1.618 1.618 0 0 1 9 2h6a1.616 1.616 0 0 1 1.447 2.342Zm-.231 2l2.207 6.62a3 3 0 0 1-.553 2.882l-2.987 3.544a2.688 2.688 0 0 1-4.108 0l-2.987-3.544a3 3 0 0 1-.553-2.882L8.613 8Z");
}

</style>
