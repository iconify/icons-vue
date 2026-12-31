<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="knpoc-cod"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:inner-shadow-fill" /></template>
<style>
.knpoc-cod {
  fill: currentColor;
  d: path("M5 2h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m14 4H9a3 3 0 0 0-3 3v10a1 1 0 0 0 2 0V9a1 1 0 0 1 1-1h10a1 1 0 0 0 0-2");
}

</style>
