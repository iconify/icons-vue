<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2cu10x-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-lock-corner-fill" /></template>
<style>
.v2cu10x-f {
  fill: currentColor;
  d: path("M19 11H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v2a3 3 0 0 1-3 3M7 8a1 1 0 1 0 0-2a1 1 0 0 0 0 2m5 10v2a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3v-2a3 3 0 0 1 3-3h7.337a1 1 0 0 1 .943 1.333a5 5 0 0 0-.195.714a1 1 0 0 1-.203.438a4 4 0 0 0-.656 1.18c-.15.429-.226.88-.226 1.335m10 0v2a2 2 0 0 1-2 2h-4a2 2 0 0 1-2-2v-2c0-.715.38-1.376 1-1.733V16a3 3 0 1 1 6 0v.267A2 2 0 0 1 22 18m-5-2h2a1 1 0 0 0-2 0m-9 1a1 1 0 1 0-2 0a1 1 0 0 0 2 0m8 3h4v-2h-4Z");
}

</style>
