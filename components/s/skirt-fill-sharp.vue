<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rzp1fkb4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:skirt-fill-sharp" /></template>
<style>
.rzp1fkb4k {
  fill: currentColor;
  d: path("M6 7V4a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v3Zm-.387 2h3.3l-1 12H3a1.002 1.002 0 0 1-.949-1.316Zm8.467 12H9.92l1-12h2.16Zm1.84-2l-.833-10h3.3l3.562 10.684A1.002 1.002 0 0 1 21 21h-4.913Z");
}

</style>
