<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xwh3mbc4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ruler-triangle-fill-sharp" /></template>
<style>
.xwh3mbc4u {
  fill: currentColor;
  d: path("M2 18h3a1 1 0 0 0 0-2H2v-2h5a1 1 0 0 0 0-2H2v-2h3a1 1 0 0 0 0-2H2V2a1.002 1.002 0 0 1 1.707-.707l19 19A1 1 0 0 1 22 22H3a1 1 0 0 1-1-1Z");
}

</style>
