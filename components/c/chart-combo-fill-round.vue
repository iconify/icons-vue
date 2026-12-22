<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sizibxbey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-combo-fill-round" /></template>
<style>
.sizibxbey {
  fill: currentColor;
  d: path("M2 4a1 1 0 0 1 2 0v4.586l1.974-1.974a5 5 0 0 1 6.309-.625l.543.362a3 3 0 0 0 3.786-.375l3.681-3.681a.999.999 0 1 1 1.414 1.414l-3.681 3.681a5 5 0 0 1-6.309.625l-.543-.362a3 3 0 0 0-3.786.375L4 11.414V16c0 1.27.804 2.405 2 2.83V16a1 1 0 0 1 2 0v3h4v-5a1 1 0 0 1 2 0v5h4v-7a1 1 0 0 1 2 0v7h1a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5Z");
}

</style>
