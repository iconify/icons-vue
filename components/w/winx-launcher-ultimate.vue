<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="mog4fo4mj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:winx-launcher-ultimate" /></template>
<style>
.mog4fo4mj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M20.07 22.346V42.5H9.5a4 4 0 0 1-4-4V24.346a2 2 0 0 1 2-2zM42.5 31.28v7.22a4 4 0 0 1-4 4H22.88V31.28zm0-5.934v2.514H22.88v-5.514H39.5a3 3 0 0 1 3 3M24 5.5l-8.037 9.276l-8.785-7.789c-.651-.576-1.678-.115-1.678.755v11.323h37V7.742c0-.87-1.027-1.331-1.678-.755l-8.785 7.789z");
}

</style>
