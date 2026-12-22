<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="np_4sk5ni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:filter-off-fill" /></template>
<style>
.np_4sk5ni {
  fill: currentColor;
  d: path("m4.707 1.293l14 14a.999.999 0 1 1-1.414 1.414L15 14.414v2.968a2 2 0 0 1-1.106 1.789l-2.552 1.276A1.618 1.618 0 0 1 9 19v-6.586L3.586 7A2 2 0 0 1 3 5.586V5c0-.677.341-1.308.909-1.677l-.616-.616a.999.999 0 1 1 1.414-1.414m11.414 8.586L9.243 3H19a2 2 0 0 1 2 2v.586A2 2 0 0 1 20.414 7l-3.586 3.586Z");
}

</style>
