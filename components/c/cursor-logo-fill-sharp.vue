<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qy7fb8buo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-logo-fill-sharp" /></template>
<style>
.qy7fb8buo {
  fill: currentColor;
  d: path("M20.294 6.634c.309.179.5.509.5.866v9c0 .357-.191.687-.5.866l-7.794 4.5a1 1 0 0 1-1 0l-7.794-4.5a1 1 0 0 1-.5-.866v-9c0-.357.191-.687.5-.866l7.794-4.5a1 1 0 0 1 1 0ZM5.206 8.077L12 12v7.845l6.794-11.768Z");
}

</style>
