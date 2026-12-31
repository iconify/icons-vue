<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cqpuabu7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-fill" /></template>
<style>
.cqpuabu7l {
  fill: currentColor;
  d: path("M22 7H2V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3Zm0 2v9a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V9Z");
}

</style>
