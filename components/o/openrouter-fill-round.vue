<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dko4jzb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:openrouter-fill-round" /></template>
<style>
.dko4jzb-c {
  fill: currentColor;
  d: path("M18 5a4 4 0 0 1 4 4c0 .692-.216 1.358-.631 1.913c-.931 1.24-2.632 1.737-4.099 1.943l4.437 4.437A1 1 0 0 1 21 19H9A7 7 0 1 1 9 5ZM5 12a4 4 0 1 0 8 0a4 4 0 0 0-8 0");
}

</style>
