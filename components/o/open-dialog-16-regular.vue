<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="z47ybg63g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:open-dialog-16-regular" /></template>
<style>
.z47ybg63g {
  fill: currentColor;
  d: path("M6.146 6.146a.5.5 0 0 1 .708 0L13 12.293V8.5a.5.5 0 0 1 1 0v5a.5.5 0 0 1-.5.5h-5a.5.5 0 0 1 0-1h3.793L6.146 6.854a.5.5 0 0 1 0-.708M12.5 2a.5.5 0 0 1 0 1h-8A1.5 1.5 0 0 0 3 4.5v8a.5.5 0 0 1-1 0v-8A2.5 2.5 0 0 1 4.5 2z");
}

</style>
