<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0wkzyb9d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-measure-fill-sharp" /></template>
<style>
.v0wkzyb9d {
  fill: currentColor;
  d: path("M4 4v1h16V4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V7H4v1a1 1 0 0 1-2 0V4a1 1 0 0 1 2 0m1 11a1 1 0 0 0 2 0v-4h2v3a1 1 0 0 0 2 0v-3h2v3a1 1 0 0 0 2 0v-3h2v4a1 1 0 0 0 2 0v-4h2a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1h2Z");
}

</style>
