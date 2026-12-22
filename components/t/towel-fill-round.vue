<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="df-0zhfcv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:towel-fill-round" /></template>
<style>
.df-0zhfcv {
  fill: currentColor;
  d: path("M4 3v1h16V3a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V6h-2v10a5 5 0 0 1-5 5h-2a5 5 0 0 1-5-5V6H4v1a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0m10 8h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2m0 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
