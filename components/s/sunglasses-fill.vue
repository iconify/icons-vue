<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zjk_-9bjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sunglasses-fill" /></template>
<style>
.zjk_-9bjq {
  fill: currentColor;
  d: path("M21 7a1 1 0 0 1 .992 1.124l-.781 6.248A3 3 0 0 1 18.234 17h-1.672a3 3 0 0 1-2.911-2.272L12.719 11h-1.438l-.932 3.728A3 3 0 0 1 7.438 17H5.766a3 3 0 0 1-2.977-2.628l-.781-6.248A.997.997 0 0 1 3 7Z");
}

</style>
