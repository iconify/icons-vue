<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b5jrvgvzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headphones-off-fill-round" /></template>
<style>
.b5jrvgvzv {
  fill: currentColor;
  d: path("M4.043 11.156a8 8 0 0 1 5.153-6.648a8 8 0 0 1 8.251 1.631l3.846-3.846a.999.999 0 1 1 1.414 1.414l-19 19a.999.999 0 1 1-1.414-1.414l1.532-1.532A3 3 0 0 1 2 17v-3c0-1.287.824-2.433 2.043-2.844m11.989-3.602a6 6 0 0 0-5.996-1.223a6 6 0 0 0-3.954 4.67A3 3 0 0 1 9 14v.586ZM18.243 11H19a3 3 0 0 1 3 3v3a3 3 0 0 1-3 3h-1a3 3 0 0 1-3-3v-2.757Z");
}

</style>
