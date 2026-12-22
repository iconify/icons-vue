<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o14w-kixx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-minus-corner-fill" /></template>
<style>
.o14w-kixx {
  fill: currentColor;
  d: path("M22 13a1 1 0 0 1-1 1h-6c-.517 0-1.025.132-1.475.385c-.026-.042-.135.062-.437.018a.9.9 0 0 1-.382-.146a.03.03 0 0 0-.032.003l-2.967-2.967a2.415 2.415 0 0 0-3.414 0L2 15.586V5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3ZM11.158 7.221a2 2 0 1 0 3.684 1.558a2 2 0 0 0-3.684-1.558m-2.865 5.486l3.751 3.751a3.01 3.01 0 0 0 1.456 3.147a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3v-.676a1 1 0 0 0 .293-.203l5.414-5.414a.415.415 0 0 1 .586 0M15 16h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
