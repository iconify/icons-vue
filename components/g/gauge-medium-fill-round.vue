<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nh7lxibue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:gauge-medium-fill-round" /></template>
<style>
.nh7lxibue {
  fill: currentColor;
  d: path("M18 20H6a1 1 0 0 1-.707-.293A9.483 9.483 0 0 1 12 3.515a9.482 9.482 0 0 1 6.707 16.192A1 1 0 0 1 18 20M11 9v4a1 1 0 0 0 2 0V9a1 1 0 0 0-2 0");
}

</style>
