<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rk682dnsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:man-fill" /></template>
<style>
.rk682dnsw {
  fill: currentColor;
  d: path("M9.236 3.832a3 3 0 1 1 5.527 2.338a3 3 0 0 1-5.527-2.338M15 16v4a2 2 0 0 1-2 2h-2a2 2 0 0 1-2-2v-4a2 2 0 0 1-2-2v-2a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3v2a2 2 0 0 1-2 2");
}

</style>
