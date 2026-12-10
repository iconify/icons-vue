<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hqml3lqat"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:checkmark-text-bullet-24-regular" /></template>
<style>
.hqml3lqat {
  fill: currentColor;
  d: path("M3.249 18.501a1.25 1.25 0 1 1 0 2.5a1.25 1.25 0 0 1 0-2.5m18.001.5a.75.75 0 0 1 .102 1.493l-.102.007H6.75a.75.75 0 0 1-.102-1.493L6.75 19zM18.72 4.22a.75.75 0 1 1 1.06 1.06L9.53 15.53a.75.75 0 0 1-1.06 0l-4.25-4.25a.75.75 0 0 1 1.06-1.06L9 13.94z");
}

</style>
