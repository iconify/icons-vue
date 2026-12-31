<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="taajt5bth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-lock-corner-fill" /></template>
<style>
.taajt5bth {
  fill: currentColor;
  d: path("M22 7v1H2V7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3M2 10h19.5a.5.5 0 0 1 0 1H18a4.99 4.99 0 0 0-4.915 4.047c-.031.16-.1.31-.202.437A4 4 0 0 0 12 17.998V19a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3Zm20 8v2a2 2 0 0 1-2 2h-4a2 2 0 0 1-2-2v-2c0-.715.38-1.376 1-1.733V16a3 3 0 1 1 6 0v.267A2 2 0 0 1 22 18M7 14a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm10 2h2a1 1 0 0 0-2 0m-1 4h4v-2h-4Z");
}

</style>
