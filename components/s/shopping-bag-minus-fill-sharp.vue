<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d7p_dy_sk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shopping-bag-minus-fill-sharp" /></template>
<style>
.d7p_dy_sk {
  fill: currentColor;
  d: path("M7.099 6a5.003 5.003 0 0 1 9.802 0H19a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1ZM9.17 6h5.66a3.002 3.002 0 0 0-5.66 0M9 15h6a1 1 0 0 0 0-2H9a1 1 0 0 0 0 2");
}

</style>
