<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="woayfbcsm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clock-pause-fill-sharp" /></template>
<style>
.woayfbcsm {
  fill: currentColor;
  d: path("M19.945 10H12V7a1 1 0 0 0-2 0v4a1 1 0 0 0 1 1h1.536a1 1 0 0 1 .905 1.425A3.03 3.03 0 0 0 13 15v3.939a1 1 0 0 1-.876.992A9.003 9.003 0 0 1 2.063 9.939A9 9 0 0 1 19.945 10M17 21a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0Z");
}

</style>
