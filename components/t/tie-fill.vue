<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yseoysboz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tie-fill" /></template>
<style>
.yseoysboz {
  fill: currentColor;
  d: path("M15.618 6H8.382l-.829-1.658A1.618 1.618 0 0 1 9 2h6a1.616 1.616 0 0 1 1.447 2.342Zm-.231 2l2.366 7.097c.24.719.053 1.511-.483 2.047L13.414 21a2 2 0 0 1-2.828 0L6.73 17.144a2 2 0 0 1-.483-2.047L8.613 8Z");
}

</style>
