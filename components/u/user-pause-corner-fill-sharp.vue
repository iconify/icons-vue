<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pk4vfmlti"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:user-pause-corner-fill-sharp" /></template>
<style>
.pk4vfmlti {
  fill: currentColor;
  d: path("M4 7a5 5 0 1 1 10.001.001A5 5 0 0 1 4 7m13 8v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m4 0v6a1 1 0 0 1-2 0v-6a1 1 0 0 1 2 0m-8 .8V21a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1a7 7 0 0 1 .937-3.498a7.006 7.006 0 0 1 9.561-2.569A1 1 0 0 1 13 15.8");
}

</style>
