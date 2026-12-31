<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rqv9x112e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:notebook-fill-sharp" /></template>
<style>
.rqv9x112e {
  fill: currentColor;
  d: path("M7 3v18H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Zm2 18V3h11a1 1 0 0 1 1 1v16a1 1 0 0 1-1 1Zm3-14a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2Zm4 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
