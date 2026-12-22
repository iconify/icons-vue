<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilmoq9mfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:car-fill" /></template>
<style>
.ilmoq9mfm {
  fill: currentColor;
  d: path("M9 19v1a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-1.171A3 3 0 0 1 3 16v-5a1 1 0 0 1 0-2h.382l2.171-4.342A3 3 0 0 1 8.236 3h7.528a3 3 0 0 1 2.683 1.658L20.618 9H21a1 1 0 0 1 0 2v5c0 1.27-.803 2.405-2 2.829V20a1 1 0 0 1-1 1h-2a1 1 0 0 1-1-1v-1Zm8.595-11.574l-.937-1.873A1 1 0 0 0 15.764 5H8.236a1 1 0 0 0-.894.553L5.618 9h12.764ZM8 13a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2Zm8.01 0H16a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2");
}

</style>
