<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d1ff58bbj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:network-mesh-fill-round" /></template>
<style>
.d1ff58bbj {
  fill: currentColor;
  d: path("M7.829 4h8.342A3 3 0 1 1 20 7.829v8.342A3 3 0 1 1 16.171 20H7.829A3 3 0 1 1 4 16.171V7.829A3 3 0 1 1 7.829 4m-.121 2.293L12 10.586l4.292-4.293A3 3 0 0 1 16.171 6H7.829q-.053.15-.121.293M6 16.171q.15.053.293.121L10.586 12L6.293 7.708A3 3 0 0 1 6 7.829Zm12-8.342a3 3 0 0 1-.293-.121L13.414 12l4.293 4.292q.143-.068.293-.121ZM7.708 17.707q.068.143.121.293h8.342q.053-.15.121-.293L12 13.414Z");
}

</style>
