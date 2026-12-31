<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="crw7opbgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:exit-fill-sharp" /></template>
<style>
.crw7opbgf {
  fill: currentColor;
  d: path("M2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v5.758l-1.879-1.879A3 3 0 0 0 15 9h-4a3 3 0 1 0 0 6h4a3 3 0 0 0 5.121 2.121L22 15.242V21a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1m15.293-6.707L18.586 13H11a1 1 0 0 1 0-2h7.586l-1.293-1.293a1 1 0 0 1 1.414-1.414l3 3a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414");
}

</style>
