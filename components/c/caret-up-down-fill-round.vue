<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="op8ny7p8d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-up-down-fill-round" /></template>
<style>
.op8ny7p8d {
  fill: currentColor;
  d: path("M15 11H9a1.416 1.416 0 0 1-1-2.414L10.586 6a2 2 0 0 1 2.828 0L16 8.586A1.416 1.416 0 0 1 15 11m-6 2h6a1.416 1.416 0 0 1 1 2.414L13.414 18a2 2 0 0 1-2.828 0L8 15.414A1.416 1.416 0 0 1 9 13");
}

</style>
