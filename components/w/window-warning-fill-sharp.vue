<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lhdjxtv1v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-warning-fill-sharp" /></template>
<style>
.lhdjxtv1v {
  fill: currentColor;
  d: path("M22 7H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1Zm0 2v11a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V9Zm-9 3a1 1 0 0 0-2 0v3a1 1 0 0 0 2 0Zm-.99 5H12a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2");
}

</style>
