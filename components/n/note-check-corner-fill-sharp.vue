<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p9mzov1rv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-check-corner-fill-sharp" /></template>
<style>
.p9mzov1rv {
  fill: currentColor;
  d: path("M4 3h16a1 1 0 0 1 1 1v8.122a1 1 0 0 1-.75.968a2.96 2.96 0 0 0-1.375.785l-1.293 1.293a1 1 0 0 1-1.175.177a3.005 3.005 0 0 0-4.01 4.156A1 1 0 0 1 11.53 21H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1m11.707 14.293L17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414");
}

</style>
