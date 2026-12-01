<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="hc9bojbvo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-lean" /></template>
<style>
.hc9bojbvo {
  fill: none;
  stroke: var(--svg-color--dedede, #dedede);
  stroke-width: var(--svg-stroke-width--1-99px, 1.99px);
  d: path("M3.06 2.81L16 27.7L28.94 2.8M10.03 15.75h11.94");
}

</style>
