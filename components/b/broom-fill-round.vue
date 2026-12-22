<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sbgto-h5c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:broom-fill-round" /></template>
<style>
.sbgto-h5c {
  fill: currentColor;
  d: path("M13 3v8h1.764a3 3 0 0 1 2.683 1.658L20 17.764A2.234 2.234 0 0 1 18 21h-3v-4a1 1 0 0 0-2 0v4h-2v-4a1 1 0 0 0-2 0v4H6a2.235 2.235 0 0 1-2-3.236l2.553-5.106A3 3 0 0 1 9.236 11H11V3a1 1 0 0 1 2 0");
}

</style>
