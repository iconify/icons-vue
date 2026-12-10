<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":12,"height":12};
const content = `<path class="ya7jzf4xk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:open-dialog-12-regular" /></template>
<style>
.ya7jzf4xk {
  fill: currentColor;
  d: path("M5.146 5.146a.5.5 0 0 1 .708 0L9 8.293V6.5a.5.5 0 0 1 1 0v3a.5.5 0 0 1-.5.5h-3a.5.5 0 0 1 0-1h1.793L5.146 5.854a.5.5 0 0 1 0-.708M8.5 2a.5.5 0 0 1 0 1H4a1 1 0 0 0-1 1v4.5a.5.5 0 0 1-1 0V4a2 2 0 0 1 2-2z");
}

</style>
