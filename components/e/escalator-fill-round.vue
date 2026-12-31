<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sxqa7bb4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:escalator-fill-round" /></template>
<style>
.sxqa7bb4x {
  fill: currentColor;
  d: path("M4.236 3.832A3 3 0 1 1 9.763 6.17a3 3 0 0 1-5.527-2.338m11.471 4.047A3 3 0 0 1 17.828 7H19a3 3 0 0 1 3 3v1a2 2 0 0 1-2 2h-.172a1 1 0 0 0-.707.293l-7.828 7.828A3 3 0 0 1 9.172 22H5a3 3 0 1 1 0-6h2.172a1 1 0 0 0 .707-.293ZM8 13a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Z");
}

</style>
