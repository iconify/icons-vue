<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yyfp51bho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:star-close-fill-sharp" /></template>
<style>
.yyfp51bho {
  fill: currentColor;
  d: path("m12.894 2.553l2.766 5.531l6.481.926a1.001 1.001 0 0 1 .566 1.697l-4.636 4.636l.915 5.493a1 1 0 0 1-.392.968a1 1 0 0 1-1.041.09L12 19.118l-5.553 2.776a1 1 0 0 1-1.041-.09a1 1 0 0 1-.392-.968l.915-5.493l-4.636-4.636a1.001 1.001 0 0 1 .566-1.697l6.481-.926l2.766-5.531a.998.998 0 0 1 1.788 0m-1.937 8.49a.999.999 0 1 0-1.414 1.414l1.043 1.043l-1.043 1.043a.999.999 0 1 0 1.414 1.414L12 14.914l1.043 1.043a.999.999 0 1 0 1.414-1.414L13.414 13.5l1.043-1.043a.999.999 0 1 0-1.414-1.414L12 12.086Z");
}

</style>
