<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kuuialb6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:server-plus-corner-fill" /></template>
<style>
.kuuialb6r {
  fill: currentColor;
  d: path("M5 3h14a3 3 0 0 1 3 3v2a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3m2 5a1 1 0 1 0 0-2a1 1 0 0 0 0 2m4.53 13H5a3 3 0 0 1-3-3v-2a3 3 0 0 1 3-3h7.344a1 1 0 0 1 1 1v.923c.024.312-.1.618-.335.826a3.006 3.006 0 0 0-.613 3.752A.997.997 0 0 1 11.53 21M19 19v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0v2h2a1 1 0 0 1 0 2ZM8 17a1 1 0 1 0-2 0a1 1 0 0 0 2 0");
}

</style>
