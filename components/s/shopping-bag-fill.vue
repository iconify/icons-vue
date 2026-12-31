<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vladez7th"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-fill" /></template>
<style>
.vladez7th {
  fill: currentColor;
  d: path("M7.099 6a5.003 5.003 0 0 1 9.802 0H17a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V9a3 3 0 0 1 3-3ZM9.17 6h5.66a3.002 3.002 0 0 0-5.66 0");
}

</style>
