<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2vunfv-v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:receipt-fill-round" /></template>
<style>
.h2vunfv-v {
  fill: currentColor;
  d: path("M8 2h8a5 5 0 0 1 5 5v13a1.616 1.616 0 0 1-2.342 1.447L16 20.118l-3.106 1.553a2 2 0 0 1-1.788 0L8 20.118l-2.658 1.329A1.618 1.618 0 0 1 3 20V7a5 5 0 0 1 5-5m0 4a1 1 0 0 0 0 2h8a1 1 0 0 0 0-2Zm0 4a1 1 0 0 0 0 2h8a1 1 0 0 0 0-2Zm0 4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2Z");
}

</style>
