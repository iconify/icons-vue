<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m75sy403w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-progress-half-fill-sharp" /></template>
<style>
.m75sy403w {
  fill: currentColor;
  d: path("M12.707 22.707a1 1 0 0 1-1.414 0l-10-10a1 1 0 0 1 0-1.414l10-10a1 1 0 0 1 1.414 0l10 10a1 1 0 0 1 0 1.414ZM20.586 12L12 3.414L3.414 12L12 20.586Zm-7.879-5.707l5 5a1 1 0 0 1 0 1.414l-5 5A1 1 0 0 1 11 17V7a1.002 1.002 0 0 1 1.707-.707");
}

</style>
