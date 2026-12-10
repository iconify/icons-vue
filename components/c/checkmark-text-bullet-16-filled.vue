<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="vrnakyb0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:checkmark-text-bullet-16-filled" /></template>
<style>
.vrnakyb0t {
  fill: currentColor;
  d: path("M2.25 11.5a1.25 1.25 0 1 1 0 2.5a1.25 1.25 0 0 1 0-2.5m12 .5a.75.75 0 0 1 0 1.5h-8.5a.75.75 0 0 1 0-1.5zm-2.28-9.53a.75.75 0 1 1 1.06 1.06l-6.5 6.5a.75.75 0 0 1-1.06 0l-2.5-2.5a.75.75 0 1 1 1.06-1.06L6 8.44z");
}

</style>
