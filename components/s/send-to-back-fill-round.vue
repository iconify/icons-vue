<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcxr9tbvf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:send-to-back-fill-round" /></template>
<style>
.kcxr9tbvf {
  fill: currentColor;
  d: path("M5 2h3a3 3 0 0 1 3 3v3a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m9 5a3 3 0 0 1 3 3a1 1 0 0 1-2 0a1 1 0 0 0-.293-.707A1 1 0 0 0 14 9a1 1 0 0 1 0-2m-4 10a3 3 0 0 1-3-3a1 1 0 0 1 2 0a1 1 0 0 0 .293.707A1 1 0 0 0 10 15a1 1 0 0 1 0 2m6-4h3a3 3 0 0 1 3 3v3a3 3 0 0 1-3 3h-3a3 3 0 0 1-3-3v-3a3 3 0 0 1 3-3");
}

</style>
