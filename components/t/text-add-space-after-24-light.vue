<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n58zz3diz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-add-space-after-24-light" /></template>
<style>
.n58zz3diz {
  fill: currentColor;
  d: path("M11.725 16.082a.5.5 0 0 1 .629.064l2.5 2.5a.5.5 0 1 1-.707.707L12 17.208l-2.146 2.146a.5.5 0 1 1-.708-.707l2.5-2.5zM20.5 12a.5.5 0 0 1 0 1h-17a.5.5 0 0 1 0-1zm0-6a.5.5 0 0 1 0 1h-17a.5.5 0 0 1 0-1z");
}

</style>
