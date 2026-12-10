<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y8t9anb3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:checkmark-text-bullet-24-light" /></template>
<style>
.y8t9anb3c {
  fill: currentColor;
  d: path("M3 19a1 1 0 1 1 0 2a1 1 0 0 1 0-2m18.5.5a.5.5 0 0 1 0 1h-15a.5.5 0 0 1 0-1zM18.896 4.396a.5.5 0 1 1 .707.708l-10.25 10.25a.5.5 0 0 1-.707 0l-4.5-4.5a.5.5 0 1 1 .708-.707L9 14.293z");
}

</style>
