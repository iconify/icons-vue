<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jut3gmbxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols-light:beam-mid-outline-sharp" /></template>
<style>
.jut3gmbxt {
  fill: currentColor;
  d: path("M19 12q0-1.69-.229-2.939q-.229-1.248-.523-2.123L5 9.575v4.83l13.248 2.637q.294-.875.523-2.123T19 12m1 0q0 1.844-.293 3.388t-.813 2.8L4 15.21V8.77l14.894-2.979q.514 1.247.81 2.797T20 12M5 9.575v4.83z");
}

</style>
