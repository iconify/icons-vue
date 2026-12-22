<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r7viyzbrb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-plus-corner-fill" /></template>
<style>
.r7viyzbrb {
  fill: currentColor;
  d: path("M10.707 3.293L12.414 5H19a3 3 0 0 1 3 3v4.347a1 1 0 0 1-1.747.665a2.996 2.996 0 0 0-4.4-.114a2.95 2.95 0 0 0-.781 1.425a1 1 0 0 1-.749.749a2.96 2.96 0 0 0-1.244.618a3 3 0 0 0-.683 3.81a.998.998 0 0 1-.866 1.5H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h5c.265 0 .52.105.707.293M19 15v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
