<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sbaz1ityh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-clock-corner-fill" /></template>
<style>
.sbaz1ityh {
  fill: currentColor;
  d: path("M22 8H2V7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3Zm-.5 2a.5.5 0 0 1 0 1H18a6.99 6.99 0 0 0-6.697 4.938a6.9 6.9 0 0 0-.255 2.937a.998.998 0 0 1-.992 1.125H5a3 3 0 0 1-3-3v-7ZM13 18a5 5 0 1 1 10.001.001A5 5 0 0 1 13 18m-4.75-4H7a1 1 0 0 0 0 2h1.25a1 1 0 0 0 0-2M15 18a3 3 0 1 0 6 0a3 3 0 0 0-6 0m4-1a1 1 0 0 1 0 2h-1a1 1 0 0 1-1-1v-1a1 1 0 0 1 2 0");
}

</style>
